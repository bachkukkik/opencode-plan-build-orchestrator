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
