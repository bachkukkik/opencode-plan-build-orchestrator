---
name: opencode-plan-build-orchestrator
description: >
  End-to-end 6-phase pipeline (problem -> fix+verify -> docs sync ->
  knowledge graph -> commit+PR -> issue triage) alternating plan and build
  modes. Works harness-natively (Claude Code, Hermes, opencode TUI) or
  delegates to opencode CLI / Hermes delegate_task waves. Applies
  karpathy-guidelines discipline at every phase.
license: MIT
compatibility: |
  Required: harness with read+write+execute tools.
  Optional companion skills (soft deps -- fallback inline if missing):
    - karpathy-guidelines       (phase 1 plan output)
    - coding-agents-docs-guideline (phase 2 docs sync)
    - graphify                  (phase 3a knowledge graph)
    - llm-wiki                  (phase 3b wiki ingest)
    - yeet                      (phase 4 commit + PR)
    - gh-address-comments       (phase 5 issue triage)
  Optional CLI: opencode-ai >= 1.16 for delegated execution.
metadata:
  author: bachkukkik
  version: "3.1.0"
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
- Pure investigation with no code changes -> plan-only pattern in
  [references/plan-build-primitives.md](references/plan-build-primitives.md)
- Tasks scoped to one phase only -> invoke the companion skill directly

## The 6-Phase Lifecycle

Deterministic pipeline of plan/build pairs -- one pair per logical concern.

```
START -> PLAN-1 Problem -> [HARD GATE] -> BUILD-1 Fix+Verify
      -> PLAN-2 Docs Gap -> BUILD-2 Apply Docs
      -> PLAN-3 Knowledge Layer -> BUILD-3 Graph + Wiki
      -> PLAN-4 Commit Plan -> BUILD-4 Push + PR
      -> PLAN-5 Triage -> BUILD-5 Close+Comment -> END
```

### Phase summary table

| # | Plan output | Build artifacts | Soft-dep skill | Skip rule |
|---|------------|-----------------|----------------|-----------|
| 1 | Root-cause matrix + assumptions | Code/test edits; verifications green | karpathy-guidelines | no code changes needed |
| 2 | Docs gap matrix | Surgical doc edits | coding-agents-docs-guideline | no `docs/` directory |
| 3 | Knowledge layer plan | graphify-out regen + wiki pages | graphify, llm-wiki | no graphify/skill; no wiki/skill |
| 4 | Commit breakdown (N commits) | Branch + commits + push + draft PR | yeet | no git repo / no GH remote |
| 5 | Triage table (close/comment/leave) | `gh issue close` x N, comment x M | gh-address-comments | no open issues |

## Approval Gates

**HARD gate (after PLAN-1):** Agent presents the plan and **stops** for an
explicit user response. PLAN-1 establishes scope; getting it wrong wastes
the pipeline. **SOFT gates** (after PLAN-2, PLAN-4, PLAN-5): auto-proceed
unless a literal open question exists. **No gates** (PLAN-3, every BUILD):
auto-chain unconditionally.

## Model Tiers per Phase

| Tier    | Phases                | Why                                                       |
|---------|-----------------------|-----------------------------------------------------------|
| Strong  | PLAN-1, PLAN-5        | Diagnosis; getting it wrong cascades                      |
| General | BUILD-1/2/3, PLAN-2/3 | Plan did the thinking; execution targets explicit criteria|
| Weakest | PLAN-4, BUILD-4/5     | Pure git/gh mechanics                                     |

See [references/model-tiers.md](references/model-tiers.md) for tier-to-model
mapping, per-mode application, and cost tradeoff guidance.

## Execution: Three Modes

### Mode A: Harness-native (default, recommended)

Agent alternates thinking and acting per phase. No shelling out.

- **Plan mode** = read-only tools (Read, Glob, Grep, WebFetch). No edits or
  writes. Produces structured output.
- **Build mode** = read+write+execute tools (Edit, Write, Bash) to implement
  the plan.
- The "mode switch" is behavioral -- the agent announces each switch
  ("Switching to BUILD mode for Phase 1"). Works in any harness with
  standard tools.

### Mode B: opencode-delegated (optional)

Harness shells out to `opencode` CLI for each phase. Requires opencode >= 1.16.

- Phase N plan: `opencode run --agent plan --title "Plan: <X>" "<prompt>" --dir <workdir>`
- Phase N build: `opencode run --agent build -s "$SESSION_ID" "Implement the plan."`
- Always pass `-s <SESSION_ID>` after the first call to preserve context.
- Use `--model` to apply tier-per-phase.

Includes decision framework (when to plan vs build directly), orchestration
loop pseudocode, context threading (opencode sessions vs Hermes delegate_task),
model selection per phase, lean worker rules for headless delegation, and
prompt design rules for workers.
Full CLI reference: [references/plan-build-primitives.md](references/plan-build-primitives.md).

### Mode C: Hermes delegate_task waves (parallel)

Inside Hermes with `delegate_task` available, dispatch phases as parallel
subagent waves. Faster than sequential Mode A.

- Use when: multiple phases have independent file targets, fix list is clear.
- Avoid when: tasks share file targets or need user approval.
- Pass model per wave to apply tiers.

Wave decomposition, context passing, and pitfalls in
[references/hermes-delegate-task-waves.md](references/hermes-delegate-task-waves.md).

## Per-Phase Template

### Plan-phase output schema

Each plan output MUST include:

1. **Structured table or matrix** -- root causes x fixes, docs x gaps,
   files x commits, issues x actions. Tables over prose.
2. **Explicit assumptions** -- one-line bullets prefixed `Assumption:`.
   If karpathy-guidelines skill is loaded, name the section accordingly.
3. **Success criteria** -- checklist of verifiable outcomes (test counts,
   file paths, exit codes, gh issue states). Each item checkable by one command.
4. **Skill acknowledgements** -- if a companion skill was loaded, note how
   its principles were applied.
5. **Trailing question or auto-proceed** -- HARD gate: yes/no question.
   SOFT gate with open question: explicit question. Otherwise: announce
   build will proceed.

### Build-phase behavior

Each build phase MUST:

1. Re-read the plan from conversation context.
2. Materialize the plan as a todo list -- one item per action + final
   verification item.
3. Execute sequentially, updating todo statuses in real time.
4. Loop on failure -- diagnose, apply targeted fix, retry. Do NOT escalate
   back to plan for the same scope.
5. Emit a summary block at the end: what changed, what passed, new state.
   The summary is the handoff signal to the next phase.

## Failure Policy

Build phases loop internally. They never escalate back to plan for the same
scope. When a command fails:

1. Read the failure output.
2. Diagnose root cause (no need to ask the user).
3. Apply a targeted, surgical fix -- minimum diff.
4. Re-run the failed command (or full verification suite if fix is broad).
5. Repeat until success criterion is met.

**Escalate back to plan only when:**

- User issues new intent requiring fresh investigation.
- Failure reveals the plan was fundamentally wrong (surface explicitly).
- Build has looped 3+ times on the same failure without progress.

## Companion Skills (Soft Dependencies)

| Phase | Companion skill              | Role                              | Fallback if missing                          |
|-------|------------------------------|-----------------------------------|----------------------------------------------|
| 1     | karpathy-guidelines          | Shapes plan output                | Inline 4 principles: think first, simplicity, surgical, goal-driven |
| 1     | security-best-practices (opt)| Review auth/secrets changes       | Skip if no security-sensitive code in scope  |
| 2     | coding-agents-docs-guideline | Doc style/structure               | Plain markdown, match existing style         |
| 3     | graphify                     | Knowledge graph regen (structural)| Skip sub-step 3a                             |
| 3     | llm-wiki                     | Wiki pages for durable insights   | Skip sub-step 3b                             |
| 4     | yeet                         | Commit + PR flow                  | Inline git/gh commands                       |
| 5     | gh-address-comments          | Issue close/comment               | Inline `gh issue close`/`gh issue comment`   |

## Optional Skip Rules

Check at the start of each plan phase. If skip condition is true, jump to
next non-skippable phase. Announce skip with a one-line reason.

- **Phase 1**: skip if pre-flight confirms no code changes needed (docs-only,
  config-only, or work already done).
- **Phase 2**: skip if `docs/` does not exist or is empty.
- **Phase 3**:
  - 3a (graphify): skip if no `graphify-out/` or no graphify skill.
  - 3b (llm-wiki): skip if no wiki at `$WIKI_PATH` (default `~/wiki`) or
    no llm-wiki skill, or Phase 1 produced no durable insights.
  - If both sub-steps skipped, skip Phase 3 entirely.
- **Phase 4**: skip if not a git repo or no GitHub remote.
- **Phase 5**: skip if `gh issue list --state open --limit 1` returns empty
  or `gh auth status` fails and user declines to authenticate.

## Pre-Flight Checks

Before entering PLAN-1, run these one-time checks:

1. **Working directory** -- confirm project root via `pwd` and
   `git rev-parse --show-toplevel`. If user provided a path, cd there.
2. **Git status** -- `git status -sb`. Note uncommitted changes.
3. **GitHub CLI** -- `gh --version && gh auth status`. If unauthenticated,
   ask user to run `gh auth login` before phase 4/5.
4. **Companion skills** -- discover which soft-dep skills are loadable.
   For Phase 3: check `graphify-out/` + graphify skill, and
   `$WIKI_PATH/SCHEMA.md` + llm-wiki skill. Cache booleans.
5. **Test runner discovery** -- find the test command (`package.json`
   scripts, `Makefile`, `tests/run.sh`, `pytest.ini`, etc.). Cache for
   BUILD-1 verification.
6. **Attached-file staleness** -- when user attaches a file as context,
   verify repo state matches via `git log --oneline -5 -- <path>` and
   `git status <path>`. If stale, surface as explicit assumption.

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
- [references/knowledge-layer-workflow.md](references/knowledge-layer-workflow.md) -- Phase 3: graphify + llm-wiki division of labor
- [references/hermes-skill-loading-in-containers.md](references/hermes-skill-loading-in-containers.md) -- Skill discovery/loading in Docker
- [references/docker-stack-issue-investigation.md](references/docker-stack-issue-investigation.md) -- Docker agent-stack investigation pattern
- [references/shell-scripting-pitfalls.md](references/shell-scripting-pitfalls.md) -- Shell pitfalls for container entrypoints
- [references/opencode-cli-reference.md](references/opencode-cli-reference.md) -- Complete `opencode run` flag reference + lean worker rules for delegation
- [references/cross-repo-adaptation-notes.md](references/cross-repo-adaptation-notes.md) -- Concepts adapted from claudecode-plan-build-orchestrator, design decisions

## Maintenance Convention

All files in this skill must stay under 250 lines. When adding new sections,
compact or relocate verbose content (especially worked examples and Docker
patterns) to keep within the limit.
