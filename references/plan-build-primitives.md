# Plan / Build Primitives

CLI-level mechanics for orchestrating OpenCode's `plan` and `build` agents via `opencode run`. This is the **delegated execution mode** reference. For the higher-level 6-phase lifecycle, see [SKILL.md](../SKILL.md).

## OpenCode Agents

| Agent    | Role                                              | Writes Code? | Best For                              |
| -------- | ------------------------------------------------- | ------------ | ------------------------------------- |
| `plan`   | Reads codebase, designs approach, asks questions  | No           | Investigation, design, architecture   |
| `build`  | Implements plans, writes files, runs tests        | Yes          | Coding, refactoring, fixing, verifying|
| `explore`| Lightweight codebase exploration (subagent)       | No           | Quick lookups, file discovery         |

## Core Flow (One Plan/Build Pair)

### Phase A: Plan

```bash
opencode run --agent plan --title "Plan: <feature>" "<prompt>" --dir <workdir>
```

Creates a new session. Capture the session ID from `opencode session list`.

### Phase B: Review

The orchestrator (you) reviews the plan output:
- Is the design sound?
- Are there open questions to resolve?
- Does the user need to approve?

### Phase C: Iterate (Optional)

Loop additional plan rounds in the same session:

```bash
opencode run --agent plan -s <session_id> "<refinement prompt>"
```

### Phase D: Build

Switch to build agent in the SAME session (plan context is preserved):

```bash
opencode run --agent build -s <session_id> "Implement the plan."
```

### Phase E: Verify

Check files created/modified, run tests, confirm requirements are met.

## Session Management

```bash
opencode session list                                    # List sessions
opencode run --agent <plan|build> -s <session_id> "<msg>" # Continue session
opencode run --agent <plan|build> -c "<msg>"              # Continue last session
opencode run --agent plan -s <session_id> --fork "<msg>"  # Fork session
```

## Context Threading

opencode sessions preserve context within a session ID. The key difference between
delegation modes:

**opencode session persistence (`-s`):** Plan agent's full conversation context is
available to the build agent in the same session. No manual context threading needed.

**Hermes delegate_task:** Each subagent starts with a blank conversation. The
orchestrator MUST pass all needed context (project root, task scope, plan artifact,
constraints) in the delegation prompt. See [hermes-delegate-task-waves.md](hermes-delegate-task-waves.md).

In both cases, the orchestrator is the single source of truth. Each phase returns
a self-contained artifact (plan or Build Summary); the orchestrator stores it and
threads the relevant pieces into the next invocation.

## Decision Framework

### When to plan first

- New feature in existing codebase -> plan -> build
- Bug with unknown root cause -> plan -> build
- Architecture change or refactor -> plan (2-3 rounds) -> build
- User asks "how should we..." -> plan only (no build)

### When to build directly

- Simple, well-defined task -> build only
- Quick script or one-off -> build only
- User says "just do it" -> build only

### How many plan rounds

| Complexity    | Rounds | Example                                    |
| ------------- | ------ | ------------------------------------------ |
| Simple        | 1      | Add a CLI flag to existing tool            |
| Medium        | 1-2    | New API endpoint with tests                |
| Complex       | 2-3    | Database migration + schema change         |
| Architectural | 3+     | Refactor module boundaries, change build system |

## Orchestration Loop

```
1. Receive user prompt
2. Assess complexity -> decide: plan+build or build-only
3. If plan+build:
   a. Dispatch plan agent with scoped prompt
   b. Review plan quality:
      - Missing edge cases? -> another plan round with feedback
      - Open questions? -> ask user (HARD gate) or resolve autonomously
      - Good to go? -> proceed to build
   c. Dispatch build agent with approved plan threaded in
   d. Verify output (check files, run tests)
   e. Report to user
4. If build-only:
   a. Dispatch build agent directly
   b. Verify output
   c. Report to user
```

## Prompt Design for Delegated Workers

Rules for writing prompts that go to opencode agents or Hermes subagents:

- **One concern per call.** Don't batch unrelated tasks into one invocation.
  Split them so failures are isolated and progress is observable.
- **Never ask a worker to hand-type large artifacts.** A 50-100KB fixture is
  ~25K output tokens -- minutes of pure generation. Instruct the worker to
  write a small generator script and run it instead.
- **Thread context explicitly.** Either resume the same session (`-s`) or paste
  the prior phase's plan/Build Summary into the prompt. Don't assume the worker
  knows anything beyond what's in the prompt.

## Model Selection per Phase

Match the model to cognitive load. A bad PLAN-1 from a weak model costs more in
rework than saving a few cents on diagnosis. See [model-tiers.md](model-tiers.md).

| Tier | Phases | Why |
| ---- | ------ | --- |
| **Strong** (best available) | PLAN-1, PLAN-6 | Requirements, root-cause pinpointing, issue triage against the codebase. Getting these wrong cascades through the whole pipeline. |
| **General** (capable coding) | BUILD-2/3/4, PLAN-3/4 | Plan did the thinking; execution targets explicit, verifiable criteria. Gap matrices are derived from Phase-1 output. |
| **Weakest** (fast + cheap) | PLAN-5, BUILD-5/6 | Pure git/gh mechanics (commit breakdown, push, draft PR, issue close/comment) with single-command verification. |

Apply via `--model` on each `opencode run` call or `model` param in `delegate_task`.

## Lean Worker Rules for Headless Delegation

A bare `opencode run` without explicit flags inherits the user's full interactive
configuration. For delegated execution, pin model, format, and permissions:

```bash
LEAN="--format json --pure --dir /path/to/project"
# Strong model for PLAN-1 diagnosis
opencode run --agent plan --model anthropic/claude-sonnet-4 \
  $LEAN "Investigate the auth module and produce the Phase-1 plan."
# General model for BUILD-2 execution
opencode run --agent build --model anthropic/claude-sonnet-4 \
  $LEAN -s "$SESSION_ID" "Implement the approved plan."
# Weakest model for commit/PR mechanics
opencode run --agent build --model anthropic/claude-haiku-3.5 \
  $LEAN -s "$SESSION_ID" "Commit changes, push branch, open draft PR."
```

| Flag | Why it matters for delegation |
| ---- | ----------------------------- |
| `--model` | Without it, workers inherit the session/user default. Pin per the Model Selection table above. |
| `--pure` | Prevents plugins from loading into headless workers. Reduces startup time and token overhead. |
| `--format json` | Required for machine-readable output; default format needs fragile parsing. |
| `--dir` | Always explicit to avoid depending on the caller's CWD. |
| `--variant minimal` | Use for mechanical phases (BUILD-5/6) to reduce cost and latency. |

## Advanced Patterns

### Multi-Round Planning (Complex Features)

```bash
opencode run --agent plan --title "Plan: Feature X" "Investigate and design..."
opencode run --agent plan -s ses_abc123 "Add token refresh to the plan..."
opencode run --agent plan -s ses_abc123 "Finalize: error handling, migration, rollback."
opencode run --agent build -s ses_abc123 "Implement the complete plan."
```

### Parallel Sessions / Iterative / Plan-Only / Build-Only

**Parallel:** Use separate workdirs (or git worktrees) for independent features.
Never share one workdir across parallel sessions.
**Iterative:** When build reveals issues, switch back to `--agent plan` in the same session.
**Plan-only:** Dispatch only the plan agent, report findings. No build phase.
**Build-only:** Skip planning for simple tasks (typos, well-defined fixes).

## Common Flags

| Flag | Use |
| ---- | --- |
| `--agent plan` | Read-only agent (designs approach) |
| `--agent build` | Read+write agent (writes code, runs tests) |
| `--title "Plan: X"` | Name the session |
| `-s <session_id>` | Continue specific session |
| `-c` | Continue last session |
| `--fork` | Copy session history into new session |
| `-f <file>` | Attach file(s) to the message |
| `--model provider/model` | Override model for this run |
| `--thinking` | Show model reasoning |
| `--variant <level>` | Reasoning effort: `high`, `max`, `minimal` |
| `--dir <path>` | Set working directory |
| `--format json` | Machine-readable output |
| `--pure` | Skip plugins for headless runs |

## Cost Management

| Phase | Tokens | Duration |
| ----- | ------ | -------- |
| Plan (simple) | 5-15K | 10-30s |
| Plan (complex) | 15-50K | 30-90s |
| Build (simple) | 10-30K | 20-60s |
| Build (complex) | 50-200K | 60-300s |

## Pitfalls

- **Session ID essential** -- without `-s <id>`, every `opencode run` creates a NEW session.
- **Workdir matters** -- always specify project directory for git context.
- **Plan agent can't write** -- send it design work, not implementation.
- **Build agent needs plan context** -- continue same session (`-s`) from plan to build.
- **Do NOT use `/exit`** in interactive sessions -- it opens agent selector. Use Ctrl+C.
- **Interactive TUI needs `pty=true`**. `opencode run` does NOT need pty.

## Cross-References

- [SKILL.md](../SKILL.md) -- 6-phase lifecycle
- [opencode-cli-reference.md](opencode-cli-reference.md) -- Complete flag reference
- [hermes-delegate-task-waves.md](hermes-delegate-task-waves.md) -- Mode C: parallel waves
- [issue-resolution-workflow.md](issue-resolution-workflow.md) -- FSM, failure patterns
- [model-tiers.md](model-tiers.md) -- Tier-to-model mapping and cost tradeoffs
- [pitfalls.md](pitfalls.md) -- Consolidated pitfalls
