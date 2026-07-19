# Knowledge Layer Workflow: graphify + llm-wiki

Phase 4 builds the project's **knowledge layer** — the persistent record of what
the codebase *is* (structure) and what we *learned* about it (synthesis).

| Sub-step | Skill    | Question answered                          | Output                     | Regenerable? |
| -------- | -------- | ------------------------------------------ | -------------------------- | ------------ |
| 4a       | graphify | "What is structurally in this codebase?"   | `graphify-out/` graph+report | Yes (AST+LLM) |
| 4b       | llm-wiki | "What have we learned that isn't in code?" | Pages in `$WIKI_PATH`       | No (editorial) |

Both are **soft dependencies** — Phase 4 runs whichever sub-steps have their
prerequisites met and skips the rest.

> **Pitfalls** — common mistakes (e.g. using the wiki as a code map, putting the
> wiki in-repo by default) are consolidated in
> [`references/pitfalls.md`](pitfalls.md).

## 1. Division of Labor

### graphify — the structural layer
Turns code/docs into a queryable knowledge graph with community detection and an
audit trail (every edge tagged EXTRACTED / INFERRED / AMBIGUOUS with confidence).
It is the **map** of what exists.

- Structural queries: dependency paths, "what imports X"
- Cross-document surprise via community detection
- Agent-facing MCP query surface
- Cheap regen: `--update` re-extracts only changed files; code-only changes skip LLM

**Rule:** anything reconstructable from source files belongs in the graph,
*not* in the wiki.

### llm-wiki — the editorial layer
A curated Obsidian-compatible markdown knowledge base that compounds editorial
decisions over time. It is the **journal** of what source files cannot tell you.
Use it for: decision rationale, discovered constraints, module comparisons,
postmortems, domain glossary entries.

**Rule:** wiki content does NOT regenerate. If you don't write it down, you
re-derive it (or fail to) next time.

## 2. Repo Placement

```
repo/
├── docs/                # Canonical documentation (tracked, reviewed)
├── graphify-out/        # Structural knowledge graph (tracked, regenerable)
└── (no wiki here)

~/wiki/                  # Personal editorial layer (NOT tracked)
├── SCHEMA.md, index.md  # Domain conventions, content catalog
├── raw/articles/        # Immutable source copies
├── entities/            # "What is X?" pages
├── concepts/            # "Why does X work this way?" pages
└── comparisons/         # "X vs Y" pages
```

### Why the wiki lives OUTSIDE the repo
1. **Personal curation** — reflects *your* understanding, not canonical docs.
2. **Duplicates source** — raw copies in `raw/articles/` create git noise.
3. **Rots fast** — stale opinions are worse than no opinions.
4. **Agent-specific** — multiple contributors would each have their own wiki.

### When to put the wiki IN the repo
Only for a **shared team resource** curated by multiple people. Set
`WIKI_PATH=/path/in/repo/wiki`, add `wiki/raw/` to `.gitignore`, track only
curated pages, and accept the maintenance burden alongside `docs/`.
For solo developer + agent workflows, the default (outside repo) is correct.

## 3. Docker Container Wiki Integration

When running inside a Docker container, the wiki must persist across restarts
and optionally share with the host.

```
Container:  /home/hermeswebui/.hermes/wiki/   ← WIKI_PATH inside container
Host:       ~/.hermes/wiki/                    ← optional host mount target
```

### Implementation (4 files)

**1. `scripts/lib/constants.sh`:** `WIKI_DIR="${WIKI_PATH:-/home/hermeswebui/.hermes/wiki}"`

**2. `scripts/lib/wiki-init.sh`** — auto-init function sourced by entrypoint:
```bash
init_wiki() {
    [ -z "${WIKI_DIR:-}" ] && return
    [ -f "$WIKI_DIR/SCHEMA.md" ] && export WIKI_PATH="$WIKI_DIR" && return
    mkdir -p "$WIKI_DIR"/{raw/{articles,papers,transcripts,assets},entities,concepts,comparisons,queries}
    chown -R hermeswebui:hermeswebui "$WIKI_DIR"
    export WIKI_PATH="$WIKI_DIR"
}
```

**3. `scripts/entrypoint.sh`:** call `source "${LIB_DIR}/wiki-init.sh"` then `init_wiki`

**4. `docker-compose.yml`:**
```yaml
environment:
  - WIKI_PATH=${WIKI_PATH:-/home/hermeswebui/.hermes/wiki}
volumes:
  - ./data/hermes-home:/home/hermeswebui/.hermes
  # Optional: - ${HERMES_WIKI_VOLUME:-/dev/null}:/home/hermeswebui/.hermes/wiki
```

**Key decisions:** Default lives inside existing bind mount (no new volume).
Idempotent init checks `SCHEMA.md` before creating. `chown` ensures agent can
read/write. Optional host sharing via `HERMES_WIKI_VOLUME` env var.
> `~` does NOT expand in Docker Compose volume source paths — use absolute
> paths or `.env` vars.

## 4. When to Use Each

```
          Is the knowledge reconstructable from source files?
                       |
           +-----------+-----------+
           | YES                   | NO
           v                       v
     graphify covers it       llm-wiki covers it
```

| Situation | graphify | llm-wiki |
| --------- | -------- | -------- |
| "What imports `auth.py`?" | Yes | No |
| "Shortest path `UserAPI` → `Database`" | Yes | No |
| "Why did we reject JWT in favor of session cookies?" | No | Yes |
| "What did we learn from the May 2026 auth outage?" | No | Yes |
| "`PaymentProcessor` vs `RefundHandler` — when to use each?" | Partial | Yes |
| "What does 'settlement' mean in this codebase?" | No | Yes |

## 5. Trigger Conditions (Phase 4)

### Sub-step 4a: graphify regen
**Run when ALL of:** `graphify-out/` exists (or user invoked graphify before),
`graphify` skill is loadable, Phase 2 modified tracked files.
**Skip when:** no `graphify-out/` and no init request, or skill is missing.

### Sub-step 4b: llm-wiki ingest
**Run when ALL of:** wiki exists at `$WIKI_PATH` (`SCHEMA.md` + `index.md`),
`llm-wiki` skill is loadable, Phase 1 produced a **durable insight**.
**Skip when:** no wiki (don't init mid-run without consent), skill missing,
or Phases 1-2 were routine.

#### Durable insight checklist
1. **Architectural decision with rejected alternative** — "chose X over Y because Z"
2. **Discovered constraint not visible in code** — module init ordering, shared state
3. **Workaround for upstream issue** — pinned version, vendor patch
4. **Domain-specific term used non-standardly** — "'settlement' means X here, not Y"
5. **Cross-module comparison surfaced by graphify** — surprising cluster → comparison page

If none apply, skip. Routine fixes (typo, test flakiness, dep bump) are not durable.

## 6. The Handoff: graph → wiki

graphify and llm-wiki feed each other.

### graphify seeds wiki topics
After 4a, read `GRAPH_REPORT.md`. Three sections are candidates:
1. **God Nodes** → `concepts/` page explaining *why* the node is central
2. **Surprising Connections** → `comparisons/` page explaining the cross-community link
3. **Low-cohesion communities** → `concepts/` page diagnosing the smell

### wiki cites graph nodes
```markdown
The auth middleware ([[node:auth-middleware]]) is the highest-degree node
(degree=47). We chose session cookies over JWTs in 2026-04 because [...]
```
This lets readers jump from the wiki's *why* to the graph's *what*.

## 7. Execution Sequence

Phase 4 runs 4a and 4b **sequentially** (4b often reads 4a's output):
```
PLAN-4
  +-- Plan graph regen scope (which files changed? --update?)
  +-- Plan wiki ingest scope (durable insights from Phase 1?)
BUILD-4
  +-- 4a: graphify --update (or full /graphify if first run)
  +-- 4b: llm-wiki ingest → read GRAPH_REPORT, file pages, update index/log
```

## 8. Companion Skill Discovery

During pre-flight checks, probe for both skills:
```
graphify:   check for graphify-out/ AND graphify skill loadable
llm-wiki:   check for $WIKI_PATH/SCHEMA.md AND llm-wiki skill loadable
```
Cache the four booleans — they determine which Phase 4 sub-steps run.
Report in pre-flight summary (e.g. `graphify: ready` or `graphify: skip (no graphify-out/)`).

## 9. Reference

- graphify: https://github.com/safishamsi/graphify
- llm-wiki: based on Karpathy's LLM Wiki pattern
  (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- Both loaded via `skill_view(name='graphify')` / `skill_view(name='llm-wiki')`.
