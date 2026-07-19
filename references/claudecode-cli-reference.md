# Claude Code CLI Reference (Mode D)

Complete reference for delegating plan/build phases to the **Claude Code CLI**
(`claude`) headlessly -- the CLI sibling of Mode B (opencode). Use this when the
orchestrator is itself an agent shelling out to `claude -p` per phase. For the
higher-level 6-phase lifecycle, see [SKILL.md](../SKILL.md).

## Key Difference from opencode

Claude Code has **no named `plan`/`build` agents**. The plan/build split is
expressed through `--permission-mode`:

| Phase kind | opencode              | Claude Code                              |
| ---------- | --------------------- | ---------------------------------------- |
| Plan       | `--agent plan`        | `--permission-mode plan` (read-only)     |
| Build      | `--agent build`       | `--permission-mode acceptEdits` (or `default`) |
| Workdir    | `--dir <path>`        | `cd <path>` first (no `--dir` flag)      |
| Session id | `opencode session list` | `session_id` field in `--output-format json` |
| Continue   | `-s <id>`             | `--resume <id>` (run from same cwd)      |

This repo's [agents/plan.md](../agents/plan.md) and [agents/build.md](../agents/build.md)
are already Claude Code-compatible subagent files: drop them in `.claude/agents/`
(auto-discovered by filename + frontmatter `name`) or inject inline with `--agents`.

## Core Flow (One Plan/Build Pair)

### Phase A: Plan (read-only)

```bash
cd <workdir>
SESSION=$(claude -p --permission-mode plan --model opus \
  --output-format json "Investigate <X> and produce the Phase-1 plan." \
  | tee /dev/stderr | jq -r '.session_id')
```

`--permission-mode plan` keeps the run read-only: Claude researches and prints a
plan without editing source. In `-p` (single-shot) mode there is no interactive
"approve plan" step -- the plan is simply the final printed `result`. Capture
`session_id` from the JSON to thread context into the build call.

### Phase B: Build (resume same session, apply edits)

```bash
claude -p --resume "$SESSION" --permission-mode acceptEdits --model sonnet \
  "Implement the approved plan."
```

`--resume` continues the plan session so the build inherits full plan context.
Session lookup is scoped to the current project directory -- **run the build
from the same `cwd` as the plan.**

### Phase C: Verify

Read the printed `result` (and `total_cost_usd`) from `--output-format json`,
then check files/tests as usual.

## Run Flags

| Flag | Description |
|------|-------------|
| `-p`, `--print` | Non-interactive: run the turn(s), print the result, exit |
| `--output-format text\|json\|stream-json` | `json` includes `session_id`, `result`, `total_cost_usd`; `stream-json` needs `--verbose` |
| `--model <name>` | Tier per phase. Prefer aliases `opus`/`sonnet`/`haiku` (exact ids like `claude-sonnet-5` drift) |
| `--permission-mode <mode>` | `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions` |
| `--resume <id>`, `-r` | Continue a specific session (same cwd) with a new prompt |
| `--continue`, `-c` | Continue the most recent session in the cwd |
| `--session-id <uuid>` | Pin a new session's id (must be a valid UUID) |
| `--fork-session` | Resume into a NEW session id instead of continuing the original |
| `--dangerously-skip-permissions` | Equivalent to `--permission-mode bypassPermissions`. Trusted sandboxes only |
| `--allowedTools`, `--disallowedTools` | Permission-rule allow/deny, e.g. `--allowedTools "Bash(git diff *)" "Read"` |
| `--tools "Bash,Edit,Read"` | Restrict the built-in toolset outright |
| `--add-dir <path>` | Add directories readable/editable beyond the cwd |
| `--bare` | Skip auto-discovery of hooks/skills/MCP/CLAUDE.md -- deterministic CI |
| `--max-turns <n>` | Cap agentic turns (print mode only) |
| `--append-system-prompt "<text>"` | Append to the default system prompt (`--system-prompt` replaces it) |
| `--mcp-config <file\|json>` | Load MCP servers; `--strict-mcp-config` uses only these |
| `--settings <file\|json>` | Override settings from a file or inline JSON |

## Model Tiers per Phase (Mode D)

Prefer aliases so a pinned id doesn't go stale.

| Tier    | Phases                | `--model` |
| ------- | --------------------- | --------- |
| Strong  | PLAN-1, PLAN-6        | `opus`    |
| General | BUILD-2/3/4, PLAN-3/4 | `sonnet`  |
| Weakest | PLAN-5, BUILD-5/6     | `haiku`   |

See [model-tiers.md](model-tiers.md) for the rationale and cost tradeoffs.

## Lean Worker Rules for Headless Delegation

A bare `claude -p` inherits the user's full config (hooks, skills, MCP,
CLAUDE.md). For deterministic, unattended delegation, pin flags on every call:

| Flag | Why it matters for delegation |
| ---- | ----------------------------- |
| `--model` | Without it, workers inherit the session/user default. Pin the tier per phase. |
| `--output-format json` | Machine-readable; the only reliable way to capture `session_id` for `--resume`. |
| `--permission-mode plan` | Enforces read-only for plan phases. |
| `--resume <id>` | Threads plan context into build. Run from the same cwd (session lookup is cwd-scoped). |
| `--dangerously-skip-permissions` **or** `--permission-mode dontAsk` | Headless runs cannot answer prompts. `dontAsk` auto-denies anything not pre-approved (safer for CI); skip-permissions bypasses entirely (trusted sandboxes only). |
| `--bare` | Skips hooks/skills/MCP/CLAUDE.md discovery -- faster, deterministic, no surprise side effects. |

Canonical lean worker invocation:

```bash
cd /path/to/project
LEAN="--output-format json --bare"
# Plan (Strong, read-only)
SESSION=$(claude -p $LEAN --permission-mode plan --model opus \
  "Investigate the auth module and produce the Phase-1 plan." | jq -r '.session_id')
# Build (General, apply edits)
claude -p $LEAN --resume "$SESSION" --permission-mode acceptEdits --model sonnet \
  "Implement the approved plan."
# Commit/PR mechanics (Weakest)
claude -p $LEAN --resume "$SESSION" --permission-mode acceptEdits --model haiku \
  --allowedTools "Bash(git *)" "Bash(gh *)" "Commit changes, push branch, open draft PR."
```

## Pitfalls

- **No `--dir`** -- `cd` into the project first. `--resume` is cwd-scoped, so plan
  and build must run from the same directory (git worktrees count).
- **Session id only via JSON** -- there is no `session list`; capture
  `session_id` from `--output-format json` on the plan call.
- **`stream-json` needs `--verbose`** in print mode; add `--include-partial-messages`
  for token-level streaming.
- **`--dangerously-skip-permissions` refuses root/sudo** outside a recognized
  sandbox; a background (`--bg`) session must accept the bypass warning once first.
- **Model ids drift** -- `claude-sonnet-4-5` is superseded by `claude-sonnet-5`.
  Use aliases (`opus`/`sonnet`/`haiku`) unless you must pin a snapshot.
- **`--append-system-prompt` appends**; `--system-prompt` fully replaces the
  default. Use append to add phase constraints without losing base behavior.

## Cross-References

- [SKILL.md](../SKILL.md) -- 6-phase lifecycle, Mode D summary
- [plan-build-primitives.md](plan-build-primitives.md) -- Mode B (opencode) mechanics, shared orchestration loop
- [opencode-cli-reference.md](opencode-cli-reference.md) -- opencode flag reference (sibling of this file)
- [model-tiers.md](model-tiers.md) -- Tier-to-model mapping and cost tradeoffs
- [pitfalls.md](pitfalls.md) -- Consolidated pitfalls
- Upstream docs: `code.claude.com/docs/en/cli-reference`, `/headless`, `/permission-modes`, `/sub-agents`
