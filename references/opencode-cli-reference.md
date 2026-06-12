# OpenCode CLI Reference

Complete reference for `opencode run` flags used in plan-build orchestration.

## Commands

| Command | Description |
|---------|-------------|
| `opencode run <message>` | One-shot execution and exit |
| `opencode` | Start interactive TUI session |
| `opencode session list` | List all sessions |
| `opencode stats` | Token usage and cost statistics |
| `opencode agent list` | List available agents and permissions |
| `opencode providers` | Manage AI providers and credentials |
| `opencode models [provider]` | List available models |

## Run Flags

| Flag | Short | Type | Description |
|------|-------|------|-------------|
| `--agent <name>` | | string | Agent to use: `plan`, `build`, `explore`, `general` |
| `--continue` | `-c` | boolean | Continue the last session |
| `--session <id>` | `-s` | string | Continue a specific session |
| `--fork` | | boolean | Fork session when continuing |
| `--title <name>` | | string | Title for the session |
| `--model <provider/model>` | `-m` | string | Override model |
| `--file <path>` | `-f` | array | Attach file(s) to message |
| `--thinking` | | boolean | Show thinking blocks |
| `--variant <level>` | | string | Reasoning effort: `high`, `max`, `minimal` |
| `--format <fmt>` | | string | Output: `default` or `json` |
| `--dir <path>` | | string | Working directory |
| `--interactive` | `-i` | boolean | Interactive split-footer mode |
| `--pure` | | boolean | Run without external plugins |
| `--dangerously-skip-permissions` | | boolean | Auto-approve all permissions |
| `--attach <url>` | | string | Connect to a running `opencode serve` instance |
| `-p <password>` | | string | Password for serve auth (used with `--attach`) |

## Agents

### plan (primary)
- **Purpose:** Read-only investigation and design
- **Can write:** No (only `.opencode/plans/*.md`)
- **Permissions:** Read, glob, list, bash (read-only), question
- **Use when:** Designing features, investigating bugs, architecture review

### build (primary)
- **Purpose:** Full implementation capability
- **Can write:** Yes (all files in workdir)
- **Permissions:** Full read/write, bash, edit, create
- **Use when:** Implementing code, running tests, committing changes

### explore (subagent)
- **Purpose:** Lightweight codebase navigation
- **Can write:** No
- **Permissions:** Read, glob, list, bash, webfetch, websearch
- **Use when:** Quick file lookups, searching codebase

### general (subagent)
- **Purpose:** General-purpose assistant
- **Can write:** Yes (limited)
- **Permissions:** Most operations except todowrite
- **Use when:** Non-code tasks, research, analysis

## Interactive TUI Keybindings

| Key | Action |
|-----|--------|
| Enter | Submit message (press twice if needed) |
| Tab | Switch between agents |
| Ctrl+P | Open command palette |
| Ctrl+X L | Switch session |
| Ctrl+X M | Switch model |
| Ctrl+X N | New session |
| Ctrl+X E | Open editor |
| Ctrl+C | Exit OpenCode |

## Output Format

Use `--format json` for machine-readable output:

```bash
opencode run --format json --agent build "Fix the bug" 2>&1 | jq .
```

JSON events include: session_id, agent, model, tool_calls, messages, tokens_used.

## Serve + Attach

`opencode serve` starts a headless server. `opencode run --attach <url>` connects to it for remote delegation.

### v1.16+ behavioral change

In opencode 1.16+, `--attach` requires a pre-existing session on the serve side. It no longer auto-creates one. Calling `opencode run --attach <url>` without an active session returns:

```
Error: Session not found
```

Exit code 1 (not 0 or 124). This is not a crash -- it's a behavioral change. Tests and workflows using attach must accept exit code 1 as a valid outcome.

**Recommended pattern for delegation:** Prefer `opencode run -m <model> --format json "<prompt>"` (direct execution) over serve+attach. The attach pattern is only reliable when the orchestrator first creates a session via serve, then attaches to it.

## Lean Worker Rules for Delegation

A bare `opencode run` without explicit flags inherits the user's full interactive
configuration -- default model, all plugins, interactive permissions. For delegated
(headless) execution, pin flags explicitly on every call:

| Flag | Why it matters for delegation |
| ---- | ----------------------------- |
| `--model` | Without it, workers inherit the session/user default model, which may be overpowered (expensive) or underpowered (poor quality) for the phase. Pin per the Model Selection table in [plan-build-primitives.md](plan-build-primitives.md). |
| `--pure` | Skips loading external plugins. Reduces startup time, token overhead, and avoids plugin side-effects in headless workers. |
| `--format json` | Required for machine-readable output. The default TUI output needs fragile parsing and may buffer until session ends. |
| `--dir` | Always explicit. Avoids depending on the caller's CWD, which may differ between orchestrator and worker processes. |
| `--variant minimal` | Reduces reasoning effort for mechanical phases (BUILD-4 commit/PR, BUILD-5 issue close). Saves cost and latency. |
| `--dangerously-skip-permissions` | Headless runs cannot answer permission prompts. Without this, gated operations fail silently. Use only in trusted sandboxes. |

Canonical lean worker invocation:

```bash
LEAN="--format json --pure --dir /path/to/project"
opencode run --agent build --model anthropic/claude-sonnet-4 \
  $LEAN -s "$SESSION_ID" "Implement the approved plan."
```

Re-pass ALL flags on every `--resume`/`-s` call -- session restores conversation
context, not configuration.
