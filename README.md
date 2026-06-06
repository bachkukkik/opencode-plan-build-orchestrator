# opencode-plan-build-orchestrator

An [Agent Skills](https://agentskills.io/) compatible skill that drives a **6-phase lifecycle** (problem -> fix + verify -> docs sync -> knowledge graph -> commit + PR -> issue triage) by alternating plan and build modes. Designed for any AI agent harness (Hermes, Claude Code, opencode TUI, Codex) to take a batch of issues or a feature request all the way from "broken" to "shipped" in one autonomous run.

## What It Does (v2.1.0)

The skill defines a **deterministic pipeline of plan/build pairs**:

| # | Phase           | Plan output                          | Build artifacts                                |
| - | --------------- | ------------------------------------ | ---------------------------------------------- |
| 1 | Problem + Fix   | Root-cause matrix, assumptions, criteria | Code/test/config edits; verifications green |
| 2 | Docs Gap        | Docs x gap matrix with priority      | Surgical edits to docs                         |
| 3 | Knowledge Layer | Knowledge layer update plan (graph + wiki) | Regenerated `graphify-out/` + filed wiki pages for durable insights |
| 4 | Commit + PR     | N-commit breakdown, file -> issue mapping | Branch + commits + push + draft PR         |
| 5 | Issue Triage    | Status table per issue               | `gh issue close`/`comment`                     |

**Approval gates:** one HARD gate after PLAN-1 (user must approve scope); SOFT gates thereafter (phases auto-chain unless the agent has a literal open question).

**Failure policy:** build phases loop internally on test/command failures. They never escalate back to plan unless the user issues a new intent or 3+ retries fail.

## Two Execution Modes

- **Mode A -- Harness-native (default, recommended):** the agent itself alternates thinking/acting modes per phase. No shelling out. Works in any harness with standard tools.
- **Mode B -- opencode-delegated (optional):** the harness shells out via `opencode run --agent plan|build -s <session_id>` per phase. Useful when the orchestrator is itself an agent running outside opencode.

Mode A is described inline in [SKILL.md](SKILL.md). Mode B is documented in [references/plan-build-primitives.md](references/plan-build-primitives.md).

## Soft Dependencies (Companion Skills)

Each phase has an optional companion skill. The skill gracefully falls back to inline behavior when a companion is missing.

| Phase | Companion skill              |
| ----- | ---------------------------- |
| 1     | `karpathy-guidelines`        |
| 1 (opt) | `security-best-practices`  |
| 2     | `coding-agents-docs-guideline` |
| 3     | `graphify` (structural layer)   |
| 3     | `llm-wiki` (editorial layer)    |
| 4     | `yeet`                       |
| 5     | `gh-address-comments`        |

## Quick Start

### Install with Hermes

```bash
hermes skills install https://github.com/bachkukkik/opencode-plan-build-orchestrator
```

### Manual Install

Copy the `opencode-plan-build-orchestrator/` directory into your skills folder:
- Hermes: `~/.hermes/skills/autonomous-ai-agents/`
- VS Code / Copilot: `.agents/skills/`
- Claude Code: `.claude/skills/`
- opencode: `~/.config/opencode/skills/`

### Use It

Tell your agent any of:
- "Address the open issues in this repo"
- "Plan, fix, test, document, and PR the auth refactor"
- "Ship it release-ready"

The agent loads this skill and runs the 6-phase pipeline. You approve once after the initial plan; everything else chains autonomously.

## Directory Structure

```
opencode-plan-build-orchestrator/
├── SKILL.md                                  # Main skill (the 6-phase lifecycle)
├── LICENSE                                   # MIT
├── README.md                                 # This file
├── references/
│   ├── plan-build-primitives.md              # CLI-level plan/build mechanics (Mode B)
│   ├── issue-resolution-workflow.md          # FSM deep dive + worked example
│   ├── knowledge-layer-workflow.md           # Phase 3 graphify + llm-wiki division of labor
│   └── opencode-cli-reference.md             # Complete opencode CLI flag reference
```

## Example: End-to-End Run

```
You: "Address all open issues in this repo using karpathy skill"

Agent:
  Pre-flight: pwd, git status, gh auth, skill discovery, test runner discovery
  PLAN-1: 11-issue root cause matrix + assumptions + criteria
  -> HARD GATE
You: "yes"
  BUILD-1: 21 files edited, 4 internal loops, 70/70 tests green
  PLAN-2: 7-doc gap matrix (auto-chain)
  BUILD-2: 7 surgical doc edits
  PLAN-3: knowledge layer plan (graphify regen + llm-wiki ingest) (auto-chain)
  BUILD-3: graph regenerated + 2 wiki pages filed (auth architecture, settlement glossary)
  PLAN-4: 6-commit breakdown -> "yes all"
  BUILD-4: branch + 6 commits + push + draft PR #24
  PLAN-5: triage table -> "follow recommendation"
  BUILD-5: 8 issues closed, 1 commented, 2 left open with reason
  END
```

For the full worked example with timing, token usage, and failure-loop traces, see [references/issue-resolution-workflow.md](references/issue-resolution-workflow.md).

## Phase 3: Knowledge Layer (graphify + llm-wiki)

Phase 3 maintains two non-overlapping layers of project knowledge. Both are
optional and run independently.

| Sub-step | Skill    | Layer     | Captures                                       | Regenerable? |
| -------- | -------- | --------- | ---------------------------------------------- | ------------ |
| 3a       | graphify | Structural | Imports, calls, communities, god nodes         | Yes (from source) |
| 3b       | llm-wiki | Editorial  | Decision rationale, comparisons, glossary, postmortems | No (compounds over time) |

**Rule of thumb:** if the knowledge is reconstructable from reading the code,
it belongs in graphify. If it is not, it belongs in the wiki. If neither skill
is available, Phase 3 is skipped.

See [references/knowledge-layer-workflow.md](references/knowledge-layer-workflow.md)
for the complete division of labor, trigger conditions, and the handoff between
the two layers.

## v2.1.0 Changes

- **Added:** llm-wiki as a Phase 3 companion skill (editorial layer, complementary to graphify's structural layer)
- **Added:** `references/knowledge-layer-workflow.md` -- division of labor, trigger conditions, handoff between graphify and llm-wiki
- **Changed:** Phase 3 renamed from "Knowledge Graph" to "Knowledge Layer" (covers both sub-steps 3a graphify + 3b llm-wiki)
- **Changed:** Pre-flight checks now probe for both graphify (`graphify-out/` existence) and llm-wiki (`$WIKI_PATH/SCHEMA.md` existence)
- **Fixed:** Soft-deps frontmatter now references correct phase numbers (was off by one)

## v2.0.0 Changes

- **Breaking:** SKILL.md is now the end-to-end workflow, not just plan/build primitives. Previous plan/build CLI content moved to `references/plan-build-primitives.md`.
- **Added:** 6-phase lifecycle (Problem -> Fix -> Docs -> Graph -> Commit/PR -> Issues)
- **Added:** HARD/SOFT approval gate semantics (one HARD gate at PLAN-1, SOFT gates elsewhere)
- **Added:** Failure policy (build loops internally, never escalates to plan)
- **Added:** Soft dependency declaration for companion skills (karpathy, yeet, graphify, etc.)
- **Added:** Optional skip rules per phase (no docs -> skip phase 2, etc.)
- **Added:** Worked example reference document
- **Removed:** `references/plan-build-patterns.md` (merged into `plan-build-primitives.md`)

## Specification

This skill follows the [Agent Skills specification](https://agentskills.io/specification):
- `SKILL.md` with valid YAML frontmatter (`name`, `description`, `license`, `compatibility`, `metadata`)
- `name` matches directory name: `opencode-plan-build-orchestrator`
- `description` under 1024 characters
- Progressive disclosure: main instructions in SKILL.md, details in references/

## License

MIT
