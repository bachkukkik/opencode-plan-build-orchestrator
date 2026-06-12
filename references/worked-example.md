# Worked Example & Subagent Fan-Out Rules

> Extracted from [issue-resolution-workflow.md](issue-resolution-workflow.md) (sections 5-6).
> That document contains the full 6-phase FSM, per-phase prompt shapes, failure/loop patterns, and compression awareness.

---

## 1. Worked Example

Distilled from a real session that took a repo with 11 open GitHub issues from "broken" to "all green, PR opened, 8 issues closed" in ~100 minutes.

### 1.1 Starting state

- Repo: containerized dev environment with docker-compose
- 11 open GitHub issues ranging from auth bugs to test flakiness
- Test suite: 70 E2E tests in `tests/e2e/*.bats`, currently passing 62/70

### 1.2 Phase execution log

| Phase | Wall-clock | Companion skill loaded    | Key output                                                                                  |
| ----- | ---------- | ------------------------- | ------------------------------------------------------------------------------------------- |
| PLAN-1 | ~4 min    | karpathy-guidelines       | 11-issue matrix with root cause + fix per issue. Assumptions: openssl in container, etc.    |
| (gate) | ~30 s     | --                        | User: "yes, also plan e2e tests + real-world test"                                          |
| BUILD-1| ~58 min   | security-best-practices   | 21 files edited, 4 test-loop iterations, 70/70 tests green. 4 compressions during this phase. |
| PLAN-2 | ~33 s     | karpathy + docs guideline | 7-doc gap matrix, surgical edit per doc                                                     |
| BUILD-2| ~2.5 min  | (same)                    | 7 docs surgically edited                                                                    |
| PLAN-3 | ~12 s     | graphify, llm-wiki       | Knowledge layer plan: graphify regen scope + 2 wiki pages queued (auth decision, settlement glossary) |
| BUILD-3| ~5 min    | (same)                    | graph.html/graph.json/GRAPH_REPORT.md regenerated; 2 wiki pages filed, 1 updated, index/log updated |
| PLAN-4 | ~50 s     | yeet                      | 6-commit breakdown table. Two open questions (commit grouping, include graphify)            |
| (gate) | ~5 s      | --                        | User: "yes all"                                                                             |
| BUILD-4| ~2 min    | (same)                    | Branch + 6 commits + push + `gh pr create --draft` -> PR #24                                |
| (idle) | ~18 min   | --                        | Human reviewed the PR                                                                      |
| PLAN-5 | ~7 s      | (none, uses gh)           | 11-issue triage table, recommended close 8 + comment 1 + leave 2 open                       |
| (gate) | ~5 s      | --                        | User: "follow your recommendation"                                                          |
| BUILD-5| ~47 s     | (none)                    | 8 issues closed with comments, 1 issue commented, 2 left open                               |

**Total wall-clock:** ~100 min (including 18 min human review idle).
**Total active agent time:** ~82 min.
**Tokens consumed:** ~780K input, ~75K output, ~78K reasoning.

### 1.3 Final outcomes

- 11 issues analyzed, 8 closed, 1 commented, 2 left open with explanatory comments
- 70/70 E2E tests green (up from 62/70)
- 21 files modified across code, tests, docs, config
- Branch + draft PR with 6 focused commits
- Knowledge graph regenerated

### 1.4 What made it work

- **HARD gate after PLAN-1** caught a scope question (which upstream issues to defer)
- **SOFT gates** let phases 2-5 chain with minimal user input
- **Internal build loops** handled 3 rounds of test failures without user intervention
- **Compression** kept the workflow progressing through 4 context-window overflows
- **Companion skills** (karpathy, yeet, graphify, llm-wiki, docs guideline) standardized each phase's output

---

## 2. Subagent Fan-Out Rules

Some plan phases benefit from parallel reads. Use the harness's subagent mechanism (Task tool in opencode, sub-agent invocations in Hermes, etc.) to fan out.

### 2.1 When to fan out

- **Plan-phase reads can fan out** -- e.g. reading all docs in parallel for docs-gap analysis
- **Build-phase writes always stay in the main agent** -- serial execution prevents file conflicts

### 2.2 What to fan out

| Phase   | Read-heavy subtasks                                  | Subagent pattern                                                       |
| ------- | ---------------------------------------------------- | ---------------------------------------------------------------------- |
| PLAN-1  | Explore repo structure, find affected files          | One `explore` subagent per concern (e.g. auth, networking, test infra) |
| PLAN-2  | Read all docs in parallel                            | One `general` subagent per 5-7 docs; batch to avoid context overflow   |
| PLAN-3  | Semantic extraction for graph nodes                  | One `general` subagent per 3-4 source files; merge results in main     |
| PLAN-4  | Read staged diff, classify changes per commit        | Single subagent for diff classification                                 |
| PLAN-5  | Read all open issues in parallel                     | One subagent fetches via `gh`, main agent classifies and triages       |

### 2.3 What NEVER to fan out

- File edits (build phase)
- Git commands (commit, push)
- `gh issue close` / `gh issue comment` -- these have side effects and ordering matters
- Any command with side effects on the world outside the local repo
