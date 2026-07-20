# Antigravity CLI Reference (Mode E)

Complete reference for delegating plan/build phases to the **Antigravity CLI**
(`agy`) headlessly -- the Gemini-family sibling of Mode B (opencode) and Mode D
(Claude Code). Use this when the orchestrator is itself an agent shelling out to
`agy -p` per phase. For the higher-level 6-phase lifecycle, see [SKILL.md](../SKILL.md).

## Key Differences from opencode / Claude Code

| Feature              | opencode           | Claude Code              | Antigravity (`agy`)     |
|----------------------|--------------------|--------------------------|-------------------------|
| Plan agent           | `--agent plan`     | `--permission-mode plan` | Prompt scope (read-only instruction) |
| Build agent          | `--agent build`    | `--permission-mode acceptEdits` | Prompt scope (edit instruction) |
| Output format        | `--format json`    | `--output-format json`   | Plain text only         |
| Session continuation | `-s <id>`          | `--resume <id>`          | `-c` or `--conversation <id>` |
| Session id capture   | `session list`     | JSON `session_id` field  | Not exposed             |
| Turn cap             | N/A                | `--max-turns`            | `--print-timeout` (default 5m) |
| Workdir              | `--dir <path>`     | `cd <path>` first        | `--dir` via `--add-dir` |
| Model pin            | `--model`          | `--model`                | `--model '<display name>'` |

## Core Flow (One Plan/Build Pair)

### Phase A: Plan (read-only via prompt)

```bash
PLAN=$(agy -p "Investigate <X> and produce the Phase-1 plan. Read-only: do not edit files." \
  --model 'Gemini 3.1 Pro (High)' \
  --add-dir /path/to/project)
```

`agy -p` runs the prompt non-interactively and exits. The plan is the full stdout.
There is no JSON envelope -- capture plain text directly.

### Phase B: Build (paste plan into build prompt)

```bash
agy -p "Implement the following plan:\n\n$PLAN" \
  --model 'Gemini 3.1 Pro (High)' \
  --add-dir /path/to/project \
  --dangerously-skip-permissions
```

No session threading available for delegated execution -- paste the plan text into
the build prompt.

### Phase C: Verify

Read stdout from both plan and build runs, then check files/tests as usual.

## Run Flags

| Flag | Description |
|------|-------------|
| `-p`, `--print` | Non-interactive: run the prompt, print result, exit |
| `--model '<name>'` | Pick the engine (display strings from `agy models`) |
| `--add-dir <path>` | Add directory readable/editable beyond cwd (repeatable) |
| `--continue` / `-c` | Continue the most recent conversation |
| `--conversation <id>` | Continue a specific conversation |
| `--dangerously-skip-permissions` | Auto-approve all permissions (trusted sandboxes) |
| `--print-timeout <dur>` | Timeout for print runs (default 5m, e.g. `20m`) |
| `--sandbox` | Run in sandbox mode |
| `-i`, `--prompt-interactive` | Interactive multi-turn TUI |

## Model Selection per Phase (Mode E)

Run `agy models` for exact display strings. Examples:

| Tier | Phases | Model |
|------|--------|-------|
| Strong | PLAN-1, PLAN-6 | `'Gemini 3.1 Pro (High)'` |
| General | BUILD-2/3/4, PLAN-3/4 | `'Gemini 3.1 Pro (High)'` or `'Claude Opus 4.6 (Thinking)'` |
| Weakest | PLAN-5, BUILD-5/6 | `'Gemini 3.1 Pro (High)'` |

See [model-tiers.md](model-tiers.md) for the rationale and cost tradeoffs.

## Lean Worker Rules for Headless Delegation

A bare `agy -p` inherits the user's full config. For deterministic, unattended
delegation, pin flags on every call:

| Flag | Why it matters for delegation |
|------|-------------------------------|
| `--model` | Without it, workers inherit the session/user default. Pin per the tier table. |
| `--add-dir` | Always explicit. Avoids depending on the caller's CWD. |
| `--dangerously-skip-permissions` | Headless runs cannot answer permission prompts. Trusted sandboxes only. |
| `--print-timeout` | Bound the run duration (default 5m). Raise for long tasks. |

Canonical lean worker invocation:

```bash
LEAN="--add-dir /path/to/project"
# Plan (Strong, read-only by prompt scope)
PLAN=$(agy -p $LEAN --model 'Gemini 3.1 Pro (High)' \
  "Investigate the auth module and produce the Phase-1 plan. Read-only: do not edit files.")
# Build (General, apply edits)
agy -p $LEAN --model 'Gemini 3.1 Pro (High)' --dangerously-skip-permissions \
  "Implement the following plan:\n\n$PLAN"
# Commit/PR mechanics (Weakest)
agy -p $LEAN --model 'Gemini 3.1 Pro (High)' --dangerously-skip-permissions \
  "Commit changes, push branch, open draft PR."
```

## Long / Bounded Runs

For tasks that need more than one turn, background the agent:

```bash
terminal(command="agy -p 'Implement the change in TASK.md and run tests' --dangerously-skip-permissions --add-dir /path/to/repo", background=true, notify_on_complete=true)
```

## Session Continuation (less useful for delegation)

`agy -c` continues the most recent conversation; `--conversation <id>` targets
a specific one. Unlike opencode's `-s` or Claude Code's `--resume`, there is no
structured session-id capture from `-p` output, so session threading is unreliable
for orchestration. Prefer fresh `-p` calls with plan text pasted into the prompt.

## Pitfalls

- **Plain text only** -- no `--output-format json`, no result envelope with
  `session_id` or cost. Parse stdout directly.
- **No `--max-turns`** -- bound print runs with `--print-timeout` (default 5m).
  Pair with the `terminal` `timeout=` so the outer call doesn't cut the run short.
- **No session id from `-p`** -- cannot capture a session_id to thread into the
  build call. Paste plan text into the build prompt instead.
- **Model display strings** -- use exact strings from `agy models` (e.g.
  `'Gemini 3.1 Pro (High)'` with spaces and parens in single quotes).
- **`--add-dir` not `--dir`** -- Antigravity uses `--add-dir` to grant
  read/write access to directories (repeatable).
- **Workspace identity** -- depends on launch directory and `.antigravitycli`
  project marker. Ensure the workdir has the project marker or use `--add-dir`.

## Cross-References

- [SKILL.md](../SKILL.md) -- 6-phase lifecycle, Mode E summary
- [plan-build-primitives.md](plan-build-primitives.md) -- Mode B (opencode) mechanics, shared orchestration loop
- [claudecode-cli-reference.md](claudecode-cli-reference.md) -- Mode D: Claude Code CLI delegation (sibling)
- [model-tiers.md](model-tiers.md) -- Tier-to-model mapping and cost tradeoffs
- [pitfalls.md](pitfalls.md) -- Consolidated pitfalls
- `antigravity-cli` skill -- Installation, auth, plugins, settings, verification
