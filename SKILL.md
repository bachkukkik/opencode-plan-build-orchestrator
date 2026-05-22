---
name: opencode-plan-build-orchestrator
description: Orchestrate OpenCode's plan and build agents in multi-round sessions. Use when you need to plan before coding, iterate on a design, or run a structured plan-then-build workflow via OpenCode CLI from any agent (Hermes, Claude Code, Codex). Supports multi-round planning with session continuity.
license: MIT
compatibility: Requires opencode CLI (npm i -g opencode-ai@latest), authenticated provider, and git repository for code tasks.
metadata:
  author: bachkukkik
  version: "1.0.0"
  spec: https://agentskills.io/specification
  source: https://github.com/bachkukkik/opencode-plan-build-orchestrator
---

# OpenCode Plan -> Build Orchestrator

Orchestrate OpenCode's two primary agents -- **plan** and **build** -- in a structured, multi-round workflow with full session continuity. Designed for any AI agent (Hermes, Claude Code, Codex, etc.) that needs to delegate coding tasks through OpenCode CLI.

## When to Use This Skill

- User asks to plan before implementing a feature
- You need to understand a codebase before making changes
- Complex refactors or architecture changes requiring design review
- Any task where "think first, code second" applies
- User explicitly asks for plan/build separation

## OpenCode Agents

| Agent | Role | Writes Code? | Best For |
|-------|------|-------------|----------|
| `plan` | Reads codebase, designs approach, asks questions | No | Investigation, design, architecture |
| `build` | Implements plans, writes files, runs tests | Yes | Coding, refactoring, fixing |
| `explore` | Lightweight codebase exploration (subagent) | No | Quick lookups, file discovery |

## Core Flow

### Phase 1: Plan

```bash
opencode run --agent plan --title "Plan: <feature>" "<prompt>" --dir <workdir>
```

This creates a new session. Capture the session ID from `opencode session list`.

### Phase 2: Review

The orchestrator (you) reviews the plan output:
- Is the design sound?
- Are there open questions to resolve?
- Does the user need to approve?

### Phase 3: Iterate (Optional)

Loop additional plan rounds in the same session:

```bash
opencode run --agent plan -s <session_id> "<refinement prompt>"
```

Repeat until the plan is solid.

### Phase 4: Build

Switch to build agent in the SAME session (plan context is preserved):

```bash
opencode run --agent build -s <session_id> "Implement the plan."
```

### Phase 5: Verify

The orchestrator verifies the build output:
- Check files created/modified
- Run tests if applicable
- Confirm the original requirements are met

## Session Management

```bash
# List sessions (find session IDs)
opencode session list

# Continue a specific session with any agent
opencode run --agent <plan|build> -s <session_id> "<message>"

# Continue last session (any agent)
opencode run --agent <plan|build> -c "<message>"

# Fork a session (copy history into new session)
opencode run --agent plan -s <session_id> --fork "<message>"
```

## Decision Framework

### When to Plan First

- New feature in existing codebase -> **plan -> build**
- Bug with unknown root cause -> **plan -> build**
- Architecture change or refactor -> **plan (2-3 rounds) -> build**
- User asks "how should we..." -> **plan only**

### When to Build Directly

- Simple, well-defined task -> **build only**
- Quick script or one-off -> **build only**
- User says "just do it" -> **build only**

### How Many Plan Rounds

| Complexity | Rounds | Example |
|------------|--------|---------|
| Simple | 1 | Add a CLI flag to existing tool |
| Medium | 1-2 | New API endpoint with tests |
| Complex | 2-3 | Database migration + schema change |
| Architectural | 3+ | Refactor module boundaries, change build system |

## Example: Full Workflow

```bash
# 1. Plan phase
opencode run --agent plan --title "Plan: Add retry logic to API" \
  "Add retry logic with exponential backoff to all API calls in src/api/. Handle network errors and 5xx responses. Include tests."

# 2. Capture session ID
opencode session list | head -3
# -> ses_abc123...

# 3. (Optional) Refine
opencode run --agent plan -s ses_abc123 \
  "Also add circuit breaker pattern. Max 3 retries. Log retry attempts."

# 4. Build
opencode run --agent build -s ses_abc123 \
  "The plan is finalized. Implement everything as designed."

# 5. Verify (orchestrator does this)
ls src/api/  # check files
npm test     # run tests
```

## Common Flags

| Flag | Use |
|------|-----|
| `--agent plan` | Use plan agent (read-only, designs approach) |
| `--agent build` | Use build agent (writes code, runs tests) |
| `--title "Plan: X"` | Name the session for easy discovery |
| `-s <session_id>` | Continue specific session |
| `-c` | Continue last session |
| `--fork` | Copy session history into new session |
| `-f <file>` | Attach file(s) to the message |
| `--model provider/model` | Override model for this run |
| `--thinking` | Show model reasoning |
| `--dir <path>` | Set working directory |

## Pitfalls

- **Do NOT use `/exit`** in interactive sessions -- it opens agent selector, not exit. Use Ctrl+C.
- **Interactive TUI requires `pty=true`** in agent process tools. `opencode run` does NOT need pty.
- **Session ID is essential** -- without `-s <id>`, `opencode run` creates a NEW session every time.
- **Workdir matters** -- always specify the project directory. OpenCode uses it for git context and file operations.
- **Plan agent can't write** -- if you send code instructions to plan agent, it will only design, not implement.
- **Build agent needs plan context** -- always continue the same session (`-s`) from plan to build so build agent reads the plan history.

## Verification Checklist

After build completes:

1. Check `opencode session list` for the session (confirms it saved)
2. Verify files created/modified in the workdir
3. Run tests if applicable
4. Review key changes for correctness
5. Report concrete outcomes to user

## References

- See [references/plan-build-patterns.md](references/plan-build-patterns.md) for advanced patterns (parallel sessions, cross-session context, multi-agent coordination)
- See [references/opencode-cli-reference.md](references/opencode-cli-reference.md) for complete CLI flag reference
