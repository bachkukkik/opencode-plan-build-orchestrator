# Plan -> Build Patterns

Advanced patterns for orchestrating OpenCode's plan and build agents.

## Pattern 1: Multi-Round Planning

For complex features requiring design iteration:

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

## Pattern 2: Parallel Sessions with Separate Workdirs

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

## Pattern 3: Plan -> Build -> Plan (Iterative Development)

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

## Pattern 4: Plan-Only (Investigation)

When you just need understanding, not code changes:

```bash
opencode run --agent plan --title "Investigate: Performance bottleneck" \
  "Investigate why the /api/search endpoint is slow. Look at database queries, indexing, and caching. Report findings with specific line numbers and recommendations."

# Read the plan output, report to user
# No build phase needed
```

## Pattern 5: Build-Only (Simple Task)

When planning isn't needed:

```bash
opencode run --agent build "Fix the typo in README.md: 'recieve' -> 'receive'" --dir ~/project

# Or via interactive session for multi-step:
opencode run --agent build --title "Fix: CI pipeline" \
  "The CI pipeline is failing because tests expect Python 3.12 but CI runs 3.11. Update pyproject.toml and .github/workflows/test.yml." --dir ~/project
```

## Pattern 6: Hermes Orchestration Loop

Full orchestration from an AI agent (Hermes, Claude Code, etc.):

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

## Session ID Extraction

After any `opencode run`, find the session ID:

```bash
# Most recent session (what you just created)
opencode session list | head -3

# Parse just the ID
opencode session list | head -2 | tail -1 | awk '{print $1}'
```

## Cost Management

| Phase | Approximate Tokens | Duration |
|-------|-------------------|----------|
| Plan (simple) | 5-15K | 10-30s |
| Plan (complex) | 15-50K | 30-90s |
| Build (simple) | 10-30K | 20-60s |
| Build (complex) | 50-200K | 60-300s |
| Full plan+build | 20-250K | 30-400s |

Check cumulative costs:

```bash
opencode stats --days 7
opencode stats --models <model-name>
```
