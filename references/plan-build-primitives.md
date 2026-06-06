# Plan / Build Primitives

CLI-level mechanics for orchestrating OpenCode's `plan` and `build` agents via `opencode run`. This is the **delegated execution mode** reference. For the higher-level 6-phase lifecycle (problem -> fix -> docs -> ship -> close), see [SKILL.md](../SKILL.md).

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

Repeat until the plan is solid.

### Phase D: Build

Switch to build agent in the SAME session (plan context is preserved):

```bash
opencode run --agent build -s <session_id> "Implement the plan."
```

### Phase E: Verify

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

## Session ID Extraction

After any `opencode run`, find the session ID:

```bash
# Most recent session (what you just created)
opencode session list | head -3

# Parse just the ID
opencode session list | head -2 | tail -1 | awk '{print $1}'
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

| Complexity    | Rounds | Example                                    |
| ------------- | ------ | ------------------------------------------ |
| Simple        | 1      | Add a CLI flag to existing tool            |
| Medium        | 1-2    | New API endpoint with tests                |
| Complex       | 2-3    | Database migration + schema change         |
| Architectural | 3+     | Refactor module boundaries, change build system |

## Advanced Patterns

### Multi-Round Planning (Complex Features)

```bash
# Round 1: Initial investigation
opencode run --agent plan --title "Plan: Feature X" \
  "Investigate how the auth module works and design a plan to add OAuth2 support."

# Round 2: Refine based on findings
opencode run --agent plan -s ses_abc123 \
  "The plan looks good but we also need to handle token refresh. Design the refresh flow and add it to the plan."

# Round 3: Final design review
opencode run --agent plan -s ses_abc123 \
  "Finalize the plan. Include: error handling strategy, migration path, rollback plan."

# Build when ready
opencode run --agent build -s ses_abc123 \
  "Implement the complete plan as designed. Include tests for OAuth2 flow and token refresh."
```

### Parallel Sessions with Separate Workdirs

For independent features that can be developed simultaneously:

```bash
# Session A: Feature A
opencode run --agent plan --title "Plan: Feature A" "..." --dir /tmp/feature-a

# Session B: Feature B (different workdir!)
opencode run --agent plan --title "Plan: Feature B" "..." --dir /tmp/feature-b

# Build both (they won't conflict because different directories)
opencode run --agent build -s ses_A "Implement plan." --dir /tmp/feature-a
opencode run --agent build -s ses_B "Implement plan." --dir /tmp/feature-b
```

**Important:** Never share one workdir across parallel sessions. Use git worktrees for isolation within the same repo.

### Plan -> Build -> Plan (Iterative Development)

When the build reveals issues that need re-planning:

```bash
# Initial plan
opencode run --agent plan --title "Plan: Migrate to FastAPI" \
  "Plan migration from Flask to FastAPI."

# First build attempt
opencode run --agent build -s ses_abc123 \
  "Implement the migration plan."

# Build revealed issues -- back to planning
opencode run --agent plan -s ses_abc123 \
  "The build revealed that our session middleware isn't compatible with FastAPI. Design a solution for session handling."

# Second build
opencode run --agent build -s ses_abc123 \
  "Implement the updated plan including the session middleware fix."
```

### Plan-Only (Investigation)

When you just need understanding, not code changes:

```bash
opencode run --agent plan --title "Investigate: Performance bottleneck" \
  "Investigate why the /api/search endpoint is slow. Look at database queries, indexing, and caching. Report findings with specific line numbers and recommendations."

# Read the plan output, report to user
# No build phase needed
```

### Build-Only (Simple Task)

When planning isn't needed:

```bash
opencode run --agent build "Fix the typo in README.md: 'recieve' -> 'receive'" --dir ~/project

# Or via interactive session for multi-step:
opencode run --agent build --title "Fix: CI pipeline" \
  "The CI pipeline is failing because tests expect Python 3.12 but CI runs 3.11. Update pyproject.toml and .github/workflows/test.yml." --dir ~/project
```

## Hermes / External Agent Orchestration Loop

Full orchestration from an AI agent (Hermes, Claude Code, opencode sub-session, etc.):

```
1. Receive user prompt
2. Assess complexity -> decide: plan+build or build-only
3. If plan+build:
   a. Run: opencode run --agent plan --title "Plan: ..." "<prompt>"
   b. Parse output -> extract session ID from `opencode session list`
   c. Review plan quality:
      - Missing edge cases? -> Run another plan round with feedback
      - Open questions? -> Ask user or resolve autonomously
      - Good to go? -> Proceed to build
   d. Run: opencode run --agent build -s <session_id> "Implement the plan."
   e. Verify output (check files, run tests)
   f. Report to user
4. If build-only:
   a. Run: opencode run --agent build "<prompt>"
   b. Verify output
   c. Report to user
```

## Common Flags

| Flag                          | Use                                                          |
| ----------------------------- | ------------------------------------------------------------ |
| `--agent plan`                | Use plan agent (read-only, designs approach)                 |
| `--agent build`               | Use build agent (writes code, runs tests)                    |
| `--title "Plan: X"`           | Name the session for easy discovery                          |
| `-s <session_id>`             | Continue specific session                                    |
| `-c`                          | Continue last session                                        |
| `--fork`                      | Copy session history into new session                        |
| `-f <file>`                   | Attach file(s) to the message                                |
| `--model provider/model`      | Override model for this run                                  |
| `--thinking`                  | Show model reasoning                                         |
| `--variant <level>`           | Reasoning effort: `high`, `max`, `minimal`                   |
| `--dir <path>`                | Set working directory                                         |
| `--format json`               | Machine-readable output                                      |

## Cost Management

| Phase              | Approximate Tokens | Duration   |
| ------------------ | ------------------ | ---------- |
| Plan (simple)      | 5-15K              | 10-30s     |
| Plan (complex)     | 15-50K             | 30-90s     |
| Build (simple)     | 10-30K             | 20-60s     |
| Build (complex)    | 50-200K            | 60-300s    |
| Full plan+build    | 20-250K            | 30-400s    |

```bash
opencode stats --days 7
opencode stats --models <model-name>
```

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
