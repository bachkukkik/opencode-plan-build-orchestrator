# opencode-plan-build-orchestrator

An [Agent Skills](https://agentskills.io/) compatible skill for orchestrating [OpenCode](https://opencode.ai)'s **plan** and **build** agents in multi-round sessions with full session continuity.

## What It Does

OpenCode has two primary agents:
- **plan** -- reads the codebase, designs the approach, asks questions. Does NOT write code.
- **build** -- executes the plan, writes files, runs tests, commits.

This skill teaches any AI agent (Hermes, Claude Code, Codex, etc.) how to:
1. Start a plan session
2. Iterate on the plan in the same session
3. Switch to the build agent (preserving full plan context)
4. Verify the build output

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

### Use It

Tell your agent:
> "Use OpenCode to plan and build a Python CLI tool that greets people"

The agent will load this skill and follow the plan -> build pattern.

## Directory Structure

```
opencode-plan-build-orchestrator/
├── SKILL.md                                  # Main skill (this is what agents load)
├── LICENSE                                   # MIT
├── README.md                                 # This file
├── references/
│   ├── plan-build-patterns.md                # Advanced patterns (parallel, iterative, etc.)
│   └── opencode-cli-reference.md             # Complete CLI flag reference
```

## Example Session

```bash
# 1. Plan
opencode run --agent plan --title "Plan: Greeter CLI" \
  "Design a Python CLI tool that takes a name and prints a greeting with --language and --uppercase flags"

# 2. Get session ID
opencode session list | head -3

# 3. Build (same session!)
opencode run --agent build -s ses_abc123 "Implement the plan"

# Result: 3 files created, all tests passing
```

## Specification

This skill follows the [Agent Skills specification](https://agentskills.io/specification):
- `SKILL.md` with valid YAML frontmatter (`name`, `description`, `license`, `compatibility`, `metadata`)
- `name` matches directory name: `opencode-plan-build-orchestrator`
- `description` under 1024 characters
- Progressive disclosure: main instructions in SKILL.md, details in references/

## License

MIT
