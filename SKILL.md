---
name: opencode-plan-build-orchestrator
description: >
  End-to-end 6-phase pipeline (problem -> fix+verify -> docs sync ->
  knowledge graph -> commit+PR -> issue triage) alternating plan and build
  modes. Harness-native or delegates to opencode/Claude Code/Antigravity CLI or Hermes waves.
  Applies karpathy-guidelines discipline at every phase.
license: MIT
compatibility: |
  Required: harness with read+write+execute tools.
  Optional companion skills (soft deps -- fallback inline if missing):
    - karpathy-guidelines       (phase 1 diagnosis plan)
    - security-best-practices   (phase 2 fix review, optional)
    - coding-agents-docs-guideline (phase 3 docs sync)
    - graphify                  (phase 4a knowledge graph)
    - llm-wiki                  (phase 4b wiki ingest)
    - yeet                      (phase 5 commit + PR)
    - gh-address-comments       (phase 6 issue triage)
  Optional CLI: opencode-ai >= 1.16, Claude Code (`claude`), or Antigravity (`agy`) for delegated execution.
metadata:
  author: bachkukkik
  version: "3.4.0"
  spec: https://agentskills.io/specification
  source: https://github.com/bachkukkik/opencode-plan-build-orchestrator
agents:
  - plan
  - build
---

# Plan -> Build -> Ship Orchestrator

A structured 6-phase lifecycle: **problem -> fixed + tested + documented +
committed + PR-opened + issues-closed** in one autonomous run.

See [references/issue-resolution-workflow.md](references/issue-resolution-workflow.md)
for a full worked example.

## When to Use

Trigger when the request matches any of:

- "Address issues in <repo>" / "Fix all the bugs in <tracker>"
- "Ship it" / "Make it release-ready" / "Get this to green and PR"
- "Plan, fix, test, document, and PR <feature>"
- Multi-issue / multi-file task spanning code, tests, docs, and git
- Explicit request for plan/build separation

**Do NOT use for:**

- Single-line typo fixes -> just edit
- Pure investigation, no code -> plan-only pattern in [plan-build-primitives.md](references/plan-build-primitives.md)
- Tasks scoped to one phase only -> invoke the companion skill directly

## The 6-Phase Lifecycle

Deterministic pipeline. Phases 1-2 split the diagnose->fix pair (PLAN-1 plans,
BUILD-2 executes, HARD gate between); phases 3-6 are each their own plan/build
pair. No BUILD-1 or PLAN-2 exists, by design.

```
START -> PLAN-1 Problem (diagnose) -> [HARD GATE] -> BUILD-2 Fix+Verify
      -> PLAN-3 Docs Gap -> BUILD-3 Apply Docs
      -> PLAN-4 Knowledge Layer -> BUILD-4 Graph + Wiki
      -> PLAN-5 Commit Plan -> BUILD-5 Push + PR
      -> PLAN-6 Triage -> BUILD-6 Close+Comment -> END
```

### Phase summary table

| # | Phase | Plan output | Build artifacts | Soft-dep skill | Skip rule |
|---|-------|-------------|-----------------|----------------|-----------|
| 1 | Problem | Root-cause matrix + assumptions + fix plan | (diagnosis only; executed in phase 2) | karpathy-guidelines | no code changes needed |
| 2 | Fix + Verify | (uses phase-1 plan) | Code/test edits; verifications green | security-best-practices (opt) | no code changes needed |
| 3 | Docs Gap | Docs gap matrix | Surgical doc edits | coding-agents-docs-guideline | no `docs/` directory |
| 4 | Knowledge Layer | Knowledge layer plan | graphify-out regen + wiki pages | graphify, llm-wiki | no graphify/skill; no wiki/skill |
| 5 | Commit + PR | Commit breakdown (N commits) | Branch + commits + push + draft PR | yeet | no git repo / no GH remote |
| 6 | Issue Triage | Triage table (close/comment/leave) | `gh issue close` x N, comment x M | gh-address-comments | no open issues |

## Approval Gates

**HARD gate (after PLAN-1):** Agent presents the plan and **stops** for an
explicit user response. PLAN-1 establishes scope; getting it wrong wastes
the pipeline. **SOFT gates** (after PLAN-3, PLAN-5, PLAN-6): auto-proceed
unless a literal open question exists. **No gates** (PLAN-4, every BUILD):
auto-chain unconditionally.

## Model Tiers per Phase

| Tier    | Phases                  | Why                                                       |
|---------|-------------------------|-----------------------------------------------------------|
| Strong  | PLAN-1, PLAN-6          | Diagnosis and triage; getting it wrong cascades           |
| General | BUILD-2/3/4, PLAN-3/4   | Plan did the thinking; execution targets explicit criteria|
| Weakest | PLAN-5, BUILD-5/6       | Pure git/gh mechanics                                     |

Tier-to-model mapping, per-mode application, and cost tradeoffs:
[references/model-tiers.md](references/model-tiers.md).

## Execution: Five Modes

### Mode A: Harness-native (default, recommended)

Agent alternates thinking/acting per phase, no shelling out. **Plan mode** =
read-only tools (Read, Glob, Grep, WebFetch), produces the structured plan;
**build mode** = read+write+execute (Edit, Write, Bash). The switch is behavioral
-- the agent announces it ("Switching to BUILD mode for Phase 2").

### Mode B: opencode-delegated (optional)

Harness shells out to `opencode` CLI per phase (opencode >= 1.16).

- Plan: `opencode run --agent plan "<prompt>" --dir <workdir>` (capture session id)
- Build: `opencode run --agent build -s "$SESSION_ID" --model <tier> "Implement the plan."`

Decision framework, context threading, lean worker rules, prompt design:
[references/plan-build-primitives.md](references/plan-build-primitives.md).

### Mode C: Hermes delegate_task waves (parallel)

Inside Hermes with `delegate_task`, dispatch phases as parallel subagent waves
(faster than Mode A). Use when phases have independent file targets; avoid when
tasks share files or need user approval. Pass model per wave for tiers.
Decomposition + pitfalls: [references/hermes-delegate-task-waves.md](references/hermes-delegate-task-waves.md).

### Mode D: Claude Code-delegated (optional)

Harness shells out to the Claude Code CLI (`claude -p`) per phase -- the CLI
sibling of Mode B. No named agents; the plan/build split is via `--permission-mode`.

- Plan: `cd <workdir> && claude -p --permission-mode plan --model opus --output-format json "<prompt>"` (capture `session_id`)
- Build: `claude -p --resume "$SESSION" --permission-mode acceptEdits --model sonnet "Implement the plan."`

Run build from the plan's cwd (`--resume` is cwd-scoped). `--bare` for CI. Flag
reference + lean worker rules: [references/claudecode-cli-reference.md](references/claudecode-cli-reference.md).

### Mode E: Antigravity CLI-delegated (optional)

Harness shells out to the Antigravity CLI (`agy -p`) per phase. No named agents;
plan/build split is via prompt scope (read-only instructions vs. edit instructions).

- Plan: `agy -p "Investigate <X> and produce the Phase-1 plan. Read-only: do not edit files." --model '<strong-model>' --add-dir <workdir>`
- Build: `agy -p "Implement the plan: <paste plan>" --model '<general-model>' --add-dir <workdir>`

Plain-text output only (no JSON envelope). Bounded by `--print-timeout` (default 5m).
No session threading -- paste plan text into build prompt. Reference:
[references/antigravity-cli-reference.md](references/antigravity-cli-reference.md).

## Per-Phase Template

### Plan-phase output schema

Each plan output MUST include: structured table/matrix (tables over prose),
explicit `Assumption:` bullets, verifiable success criteria, skill acknowledgements
if loaded, and a trailing question (HARD) or auto-proceed (SOFT/none).

### Build-phase behavior

Each build phase MUST: re-read the plan, materialize a todo list, execute
sequentially updating statuses, loop on failure (no escalating to plan),
and emit a summary block as the handoff signal.

## Failure Policy

Build phases loop internally and never escalate back to plan for the same
scope. On failure: read output -> diagnose root cause (no need to ask) ->
apply minimum-diff surgical fix -> re-run the failed command (or full suite
if the fix is broad) -> repeat until the success criterion is met.

**Escalate back to plan only when:** the user issues new intent requiring
fresh investigation; the failure reveals the plan was fundamentally wrong
(surface explicitly); or build has looped 3+ times without progress.

## Companion Skills (Soft Dependencies)

| Phase | Companion skill              | Role                              | Fallback if missing                          |
|-------|------------------------------|-----------------------------------|----------------------------------------------|
| 1     | karpathy-guidelines          | Shapes diagnosis plan             | Inline 4 principles: think first, simplicity, surgical, goal-driven |
| 2     | security-best-practices (opt)| Review auth/secrets changes       | Skip if no security-sensitive code in scope  |
| 3     | coding-agents-docs-guideline | Doc style/structure               | Plain markdown, match existing style         |
| 4     | graphify                     | Knowledge graph regen (structural)| Skip sub-step 4a                             |
| 4     | llm-wiki                     | Wiki pages for durable insights   | Skip sub-step 4b                             |
| 5     | yeet                         | Commit + PR flow                  | Inline git/gh commands                       |
| 6     | gh-address-comments          | Issue close/comment               | Inline `gh issue close`/`gh issue comment`   |

## Optional Skip Rules

Check at the start of each plan phase. If skip condition is true, jump to
next non-skippable phase. Announce skip with a one-line reason.

- **Phases 1-2** (Problem/Fix): skip both if pre-flight confirms no code
  changes needed (docs-only, config-only, or work already done).
- **Phase 3** (Docs): skip if `docs/` does not exist or is empty.
- **Phase 4** (Knowledge Layer):
  - 4a (graphify): skip if no `graphify-out/` or no graphify skill.
  - 4b (llm-wiki): skip if no wiki at `$WIKI_PATH` (default `~/wiki`) or
    no llm-wiki skill, or Phase 1 produced no durable insights.
  - If both sub-steps skipped, skip Phase 4 entirely.
- **Phase 5** (Commit + PR): skip if not a git repo or no GitHub remote.
- **Phase 6** (Issue Triage): skip if `gh issue list --state open --limit 1`
  returns empty or `gh auth status` fails and user declines to authenticate.

## Pre-Flight Checks

Before entering PLAN-1, run these one-time checks:

1. **Working directory** -- confirm project root via `pwd` and
   `git rev-parse --show-toplevel`. If user provided a path, cd there.
2. **Git status** -- `git status -sb`. Note uncommitted changes.
3. **GitHub CLI** -- `gh --version && gh auth status`. If unauthenticated,
   ask user to run `gh auth login` before phase 5/6.
4. **Companion skills** -- discover which soft-dep skills are loadable.
   For Phase 4: check `graphify-out/` + graphify skill, and
   `$WIKI_PATH/SCHEMA.md` + llm-wiki skill. Cache booleans.
5. **Test runner discovery** -- find the test command (`package.json`
   scripts, `Makefile`, `tests/run.sh`, `pytest.ini`, etc.). Cache for
   BUILD-2 verification.
6. **Attached-file staleness** -- when user attaches a file, verify repo state
   matches via `git log --oneline -5 -- <path>`. If stale, flag as assumption.

Report findings as a one-block pre-flight summary, then enter PLAN-1.

## Subagent Definitions

- [agents/plan.md](agents/plan.md) -- Read-only planning agent prompt for delegate_task
- [agents/build.md](agents/build.md) -- Read+write+execute build agent prompt for delegate_task

## References

- [references/pitfalls.md](references/pitfalls.md) -- All known pitfalls (redaction, Docker, subagents, CI, patch tool, knowledge layer)
- [references/model-tiers.md](references/model-tiers.md) -- Tier-to-model mapping, per-mode application, cost tradeoffs
- [references/issue-resolution-workflow.md](references/issue-resolution-workflow.md) -- 6-phase FSM detail, prompt shapes, failure patterns
- [references/worked-example.md](references/worked-example.md) -- Full worked example and subagent fan-out rules
- [references/hermes-delegate-task-waves.md](references/hermes-delegate-task-waves.md) -- Mode C: parallel waves, context passing, decomposition
- [references/plan-build-primitives.md](references/plan-build-primitives.md) -- Mode B: CLI plan/build mechanics, advanced patterns
- [references/claudecode-cli-reference.md](references/claudecode-cli-reference.md) -- Mode D: Claude Code (`claude`) CLI delegation reference
- [references/antigravity-cli-reference.md](references/antigravity-cli-reference.md) -- Mode E: Antigravity (`agy`) CLI delegation reference
- [references/knowledge-layer-workflow.md](references/knowledge-layer-workflow.md) -- Phase 4: graphify + llm-wiki division of labor
- [references/hermes-skill-loading-in-containers.md](references/hermes-skill-loading-in-containers.md) -- Skill discovery/loading in Docker
- [references/docker-stack-issue-investigation.md](references/docker-stack-issue-investigation.md) -- Docker agent-stack investigation pattern
- [references/shell-scripting-pitfalls.md](references/shell-scripting-pitfalls.md) -- Shell pitfalls for container entrypoints
- [references/opencode-cli-reference.md](references/opencode-cli-reference.md) -- Complete `opencode run` flag reference + lean worker rules for delegation
- [references/cross-repo-adaptation-notes.md](references/cross-repo-adaptation-notes.md) -- Concepts adapted from claudecode-plan-build-orchestrator, design decisions

## Maintenance Convention

All files in this skill must stay under 250 lines. When adding sections,
compact or relocate verbose content to keep within the limit.
