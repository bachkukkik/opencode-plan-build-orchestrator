# Hermes delegate_task Waves: Parallel Execution Mode

Mode C for the orchestrator. When running inside Hermes with `delegate_task`
available, the orchestrator can dispatch multiple phases or tasks as **parallel
waves** of subagents. This is faster than sequential Mode A and does not
require the opencode CLI like Mode B.

## When to Use

Use Mode C when:
- The harness is Hermes Agent with `delegate_task` enabled
- Multiple phases have independent file targets (e.g., Phase 3 docs fixes
  across 6+ files that don't overlap)
- The agent has already completed PLAN-1 and has a clear fix list
- The wave can be decomposed into <= 3 tasks per wave (the delegate_task
  concurrency ceiling)

Do NOT use Mode C when:
- Tasks have file-level conflicts (two subagents patching the same file)
- A task depends on the output of another task in the same wave
- The agent needs user approval before proceeding (subagents can't ask)

## Wave Decomposition Pattern

After PLAN-1 produces the fix matrix, group fixes into waves:

```
WAVE 1: Independent fix groups (parallel)
  T1: Fix HIGH-severity gaps (docs A, B, C)
  T2: Fix MEDIUM-severity gaps (docs D, E, F + new doc G)
  T3: Update AGENTS.md + align .env.example

WAVE 2: Tasks depending on Wave 1 results (parallel)
  T4: Add new bats tests (depends on doc changes being complete)
  T5: Add security-related tests (depends on doc changes being complete)
  T6: Run graphify --update (depends on all file changes being complete)

WAVE 3: Sequential (depends on Wave 2)
  T7: llm-wiki ingest (reads graphify GRAPH_REPORT.md output)
```

**Rule:** Within a wave, tasks must not touch the same files. Between waves,
sequential dependency is OK.

## Context Passing

Each subagent starts with a blank conversation. The orchestrator MUST pass:

1. **Project root** -- absolute path
2. **Task scope** -- exact file paths, gap IDs, or issue numbers
3. **Constraints** -- "Do NOT modify files outside your scope", skill names to
   follow ("Apply karpathy-guidelines: surgical changes, match existing style")
4. **Output contract** -- what the subagent must return (file list, test count,
  exit code, specific assertions)

Minimal example:
```
goal: "Fix HIGH-severity doc gaps GA-04 and GA-05 in docs/02 and docs/05"
context: |
  Project root: /path/to/project
  Apply karpathy-guidelines (surgical changes, match existing style).
  GA-04: Add gateway supervisor docs to docs/02-hermes-gateway.md
  GA-05: Fix browser-vnc ordering in docs/15-browser-human-loop.md
  Read each file first, then apply surgical fixes with patch(mode='replace').
  Do NOT modify non-docs files.
toolsets: ["file", "terminal"]
```

## Pitfalls

### Subagents can't ask the user questions
`delegate_task` subagents have no `clarify` tool. If a task is ambiguous, the
orchestrator must resolve the ambiguity BEFORE dispatching. Underspecified tasks
waste the delegation budget.

### File conflicts between parallel subagents
If two subagents in the same wave patch the same file, the second write wins
and the first is silently lost. Prevent this by:
- Checking file target lists for overlaps before dispatching
- When overlaps are unavoidable, run those tasks sequentially in separate waves

### Token budget per subagent
Each subagent has its own context window and token budget. Tasks that require
reading 20+ large files may exhaust the subagent's context. Split such tasks
into smaller chunks (5-8 files per subagent).

### Never ask a worker to hand-type large artifacts
A 50-100KB fixture is ~25K output tokens -- minutes of pure generation on any
model. Instruct the worker to write a small generator script and run it instead.
This applies to test fixtures, config datasets, and any bulk generated content.

### Verification after wave completion
The orchestrator must verify subagent output after each wave:
- `git diff --stat` to see what changed
- Check for untracked files: `git ls-files --others --exclude-standard`
- Spot-check critical files with `read_file`
- Run `bash -n` on any shell scripts in the diff (catches Unicode corruption)

### Post-wave reconciliation for shared files
Even when subagents target different files, they can overlap on shared infrastructure:
- Two subagents both create a file at the same path (e.g., `lib/config-hermes.sh`) — last writer wins
- Two subagents define the same function name in different lib modules — later-sourced module silently overwrites
- One subagent adds a function, another adds a stub of the same name — the stub wins

**After each parallel wave, run:**
```bash
# 1. Check for duplicate function definitions across lib modules
grep -h '^[a-z_]*()' lib/*.sh | sort | uniq -d

# 2. Verify all expected functions exist in the right files
grep -l 'append_browser_config' lib/*.sh  # should be exactly 1 file

# 3. Syntax check everything
for f in lib/*.sh entrypoint.sh; do bash -n "$f" || echo "FAIL: $f"; done
```
If duplicates or missing functions are found, create a reconciliation task that adds only the missing pieces — don't re-run the whole wave.

### graphify --update on docs-only changes
When Phases 1-2 had no code changes and only docs were modified, `graphify --update`
may classify the changes as "code-only" (because AST extraction finds the
markdown files are not code) and skip semantic re-extraction. The result:
the graph refreshes its structural layer but misses doc content changes.

**Check:** After graphify --update, compare the node count against the previous
run. If unchanged despite docs modifications, run a full `graphify .` instead
of `--update` to force semantic re-extraction.

## Typical Wave Plan for a Docs+Tests Session

This session's actual wave plan (reusable as a template):

| Wave | Tasks | Toolsets | Notes |
|------|-------|----------|-------|
| 1 (parallel) | HIGH doc fixes | file, terminal | 3 subagents, ~5 min each |
| 1 (parallel) | MEDIUM doc fixes | file, terminal | Independent files, no overlap |
| 1 (parallel) | AGENTS.md + env alignment | file, terminal | Different file targets |
| 2 (parallel) | New bats tests | file, terminal | Depends on docs being stable |
| 2 (parallel) | Security bats tests | file, terminal | Different test files |
| 2 (parallel) | graphify --update | terminal, file | Code-only, fast |
| 3 (sequential) | llm-wiki ingest | file, terminal | Reads graphify output |

Total wall-clock time: ~15 min with parallel waves vs ~40 min sequential.
