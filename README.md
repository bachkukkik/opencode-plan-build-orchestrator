# opencode-plan-build-orchestrator

An [Agent Skills](https://agentskills.io/) compatible skill that drives a **6-phase lifecycle** (problem -> fix + verify -> docs sync -> knowledge graph -> commit + PR -> issue triage) by alternating plan and build modes. Designed for any AI agent harness (Hermes, Claude Code, opencode TUI, Codex) to take a batch of issues or a feature request all the way from "broken" to "shipped" in one autonomous run.

## What It Does (v3.3.0)

The skill defines a **deterministic pipeline of plan/build phases**. Phases 1-2 split the diagnose->fix pair (PLAN-1 plans, BUILD-2 executes, HARD gate between); phases 3-6 are each their own plan/build pair.

| # | Phase           | Plan output                          | Build artifacts                                |
| - | --------------- | ------------------------------------ | ---------------------------------------------- |
| 1 | Problem         | Root-cause matrix, assumptions, fix plan, criteria | (diagnosis only — executed in Phase 2) |
| 2 | Fix + Verify    | (uses Phase 1 plan)                  | Code/test/config edits; verifications green    |
| 3 | Docs Gap        | Docs x gap matrix with priority      | Surgical edits to docs                         |
| 4 | Knowledge Layer | Knowledge layer update plan (graph + wiki) | Regenerated `graphify-out/` + filed wiki pages for durable insights |
| 5 | Commit + PR     | N-commit breakdown, file -> issue mapping | Branch + commits + push + draft PR         |
| 6 | Issue Triage    | Status table per issue               | `gh issue close`/`comment`                     |

**Approval gates:** one HARD gate after PLAN-1 (user must approve scope); SOFT gates thereafter (phases auto-chain unless the agent has a literal open question).

**Failure policy:** build phases loop internally on test/command failures. They never escalate back to plan unless the user issues a new intent or 3+ retries fail.

## Four Execution Modes

- **Mode A -- Harness-native (default, recommended):** the agent itself alternates thinking/acting modes per phase. No shelling out. Works in any harness with standard tools.
- **Mode B -- opencode-delegated (optional):** the harness shells out via `opencode run --agent plan|build -s <session_id>` per phase. Useful when the orchestrator is itself an agent running outside opencode.
- **Mode C -- Hermes delegate_task waves (parallel):** inside Hermes with `delegate_task`, dispatch phases as parallel subagent waves. Faster than sequential Mode A when phases have independent file targets.
- **Mode D -- Claude Code-delegated (optional):** the harness shells out to the Claude Code CLI (`claude -p`) per phase, using `--permission-mode plan` for plan phases and resuming the same session for build phases. The CLI sibling of Mode B for teams standardized on Claude Code.

Mode A is described inline in [SKILL.md](SKILL.md). Mode B is documented in [references/plan-build-primitives.md](references/plan-build-primitives.md); Mode C in [references/hermes-delegate-task-waves.md](references/hermes-delegate-task-waves.md); Mode D in [references/claudecode-cli-reference.md](references/claudecode-cli-reference.md).

## Soft Dependencies (Companion Skills)

Each phase has an optional companion skill. The skill gracefully falls back to inline behavior when a companion is missing.

| Phase | Companion skill              |
| ----- | ---------------------------- |
| 1     | `karpathy-guidelines`        |
| 2 (opt) | `security-best-practices`  |
| 3     | `coding-agents-docs-guideline` |
| 4     | `graphify` (structural layer)   |
| 4     | `llm-wiki` (editorial layer)    |
| 5     | `yeet`                       |
| 6     | `gh-address-comments`        |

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
├── agents/
│   ├── plan.md                               # Read-only planning subagent prompt
│   └── build.md                              # Read+write+execute build subagent prompt
└── references/
    ├── claudecode-cli-reference.md           # Mode D: Claude Code (`claude`) CLI delegation
    ├── cross-repo-adaptation-notes.md        # Concepts adapted from the claudecode variant
    ├── docker-stack-issue-investigation.md   # Docker agent-stack investigation pattern
    ├── hermes-delegate-task-waves.md         # Mode C: parallel wave decomposition
    ├── hermes-skill-loading-in-containers.md # Skill discovery/loading in Docker
    ├── issue-resolution-workflow.md          # 6-phase FSM deep dive
    ├── knowledge-layer-workflow.md           # Phase 4 graphify + llm-wiki division of labor
    ├── model-tiers.md                        # Tier-to-model mapping + cost tradeoffs
    ├── opencode-cli-reference.md             # Complete opencode CLI flag reference
    ├── pitfalls.md                           # 33 consolidated pitfalls (9 categories)
    ├── plan-build-primitives.md              # Mode B: CLI-level plan/build mechanics
    ├── shell-scripting-pitfalls.md           # Shell pitfalls for container entrypoints
    └── worked-example.md                     # Full worked example + subagent fan-out rules
```

## Example: End-to-End Run

```
You: "Address all open issues in this repo using karpathy skill"

Agent:
  Pre-flight: pwd, git status, gh auth, skill discovery, test runner discovery
  PLAN-1: 11-issue root cause matrix + assumptions + fix plan + criteria
  -> HARD GATE
You: "yes"
  BUILD-2: 21 files edited, 4 internal loops, 70/70 tests green
  PLAN-3: 7-doc gap matrix (auto-chain)
  BUILD-3: 7 surgical doc edits
  PLAN-4: knowledge layer plan (graphify regen + llm-wiki ingest) (auto-chain)
  BUILD-4: graph regenerated + 2 wiki pages filed (auth architecture, settlement glossary)
  PLAN-5: 6-commit breakdown -> "yes all"
  BUILD-5: branch + 6 commits + push + draft PR #24
  PLAN-6: triage table -> "follow recommendation"
  BUILD-6: 8 issues closed, 1 commented, 2 left open with reason
  END
```

For the full worked example with timing, token usage, and failure-loop traces, see [references/worked-example.md](references/worked-example.md).

## Phase 4: Knowledge Layer (graphify + llm-wiki)

Phase 4 maintains two non-overlapping layers of project knowledge. Both are
optional and run independently.

| Sub-step | Skill    | Layer     | Captures                                       | Regenerable? |
| -------- | -------- | --------- | ---------------------------------------------- | ------------ |
| 4a       | graphify | Structural | Imports, calls, communities, god nodes         | Yes (from source) |
| 4b       | llm-wiki | Editorial  | Decision rationale, comparisons, glossary, postmortems | No (compounds over time) |

**Rule of thumb:** if the knowledge is reconstructable from reading the code,
it belongs in graphify. If it is not, it belongs in the wiki. If neither skill
is available, Phase 4 is skipped.

See [references/knowledge-layer-workflow.md](references/knowledge-layer-workflow.md)
for the complete division of labor, trigger conditions, and the handoff between
the two layers.

## v3.3.0 Changes

- **Added:** Mode D — **Claude Code-delegated** execution. The harness shells out to the Claude Code CLI (`claude -p`) per phase: `--permission-mode plan` for plan phases, session resume (`--resume`) for build phases, `--model` for tier-per-phase. The CLI sibling of Mode B for teams standardized on Claude Code.
- **Added:** `references/claudecode-cli-reference.md` — complete `claude` flag reference, plan/build mapping, and lean worker rules for headless delegation.
- **Changed:** execution modes go from three to four; frontmatter, README, and `model-tiers.md` updated to document Mode D.

## v3.2.0 Changes

- **Changed:** the lifecycle now has six numbered phases. The old combined Phase 1 "Problem + Fix" is split into **Phase 1 Problem** (PLAN-1 diagnosis + HARD gate) and **Phase 2 Fix + Verify** (BUILD-2). Docs/Knowledge/Commit/Triage shift to phases 3-6.
- **Changed:** model tiers, approval gates, skip rules, and the FSM renumbered accordingly (Strong: PLAN-1/PLAN-6; General: BUILD-2/3/4, PLAN-3/4; Weakest: PLAN-5, BUILD-5/6).
- **Fixed:** `agents/plan.md` grouped PLAN-4 (commit breakdown) under the General tier; it is now correctly Weakest, matching SKILL.md and model-tiers.md.
- **Fixed:** README was stale at v2.1.0 (two execution modes, four listed references, five-phase table). Now reconciled with SKILL.md.

## v3.1.0 Changes

- **Added:** concepts adapted from `425degree-developers/claudecode-plan-build-orchestrator` — decision framework, orchestration loop, context threading, lean worker rules, prompt design rules.
- **Added:** Mode C (Hermes `delegate_task` parallel waves), consolidated pitfalls reference (33 pitfalls, 9 categories), model-tiers, worked-example, and Docker/shell-scripting references.
- **Added:** HTML-comment metadata blocks + inline tier guidance in `agents/plan.md` and `agents/build.md`.

## v2.1.0 Changes

- **Added:** llm-wiki as a Knowledge Layer companion skill (editorial layer, complementary to graphify's structural layer)
- **Added:** `references/knowledge-layer-workflow.md` -- division of labor, trigger conditions, handoff between graphify and llm-wiki
- **Changed:** Knowledge Layer phase now covers both sub-steps (graphify + llm-wiki)
- **Changed:** Pre-flight checks now probe for both graphify (`graphify-out/` existence) and llm-wiki (`$WIKI_PATH/SCHEMA.md` existence)
- **Fixed:** Soft-deps frontmatter now references correct phase numbers

## v2.0.0 Changes

- **Breaking:** SKILL.md is now the end-to-end workflow, not just plan/build primitives. Previous plan/build CLI content moved to `references/plan-build-primitives.md`.
- **Added:** multi-phase lifecycle (Problem -> Fix -> Docs -> Graph -> Commit/PR -> Issues)
- **Added:** HARD/SOFT approval gate semantics (one HARD gate at PLAN-1, SOFT gates elsewhere)
- **Added:** Failure policy (build loops internally, never escalates to plan)
- **Added:** Soft dependency declaration for companion skills (karpathy, yeet, graphify, etc.)
- **Added:** Optional skip rules per phase (no docs -> skip docs phase, etc.)
- **Added:** Worked example reference document
- **Removed:** `references/plan-build-patterns.md` (merged into `plan-build-primitives.md`)

## Specification

This skill follows the [Agent Skills specification](https://agentskills.io/specification):
- `SKILL.md` with valid YAML frontmatter (`name`, `description`, `license`, `compatibility`, `metadata`, `agents`)
- `name` matches directory name: `opencode-plan-build-orchestrator`
- `description` under 1024 characters
- Progressive disclosure: main instructions in SKILL.md, details in references/

## License

MIT
