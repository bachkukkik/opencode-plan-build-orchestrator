# The 6-Phase Issue Resolution Workflow

Deep dive on the lifecycle defined in [SKILL.md](../SKILL.md). Read this when you need:

- The full finite-state machine with state transitions and guard conditions
- Concrete prompt shapes for each phase
- Internal failure / loop patterns (what to do when tests fail mid-build)
- A worked example distilled from a real session (see [worked-example.md](worked-example.md))

## 1. Finite-State Machine

```
START -> Pre-flight (pwd, git status, gh auth, skill + test-runner discovery)
  -> PLAN-1 Problem (root-cause matrix, assumptions, fix plan, criteria)
     -> HARD GATE (user: "yes" / "proceed" / "skip X")
  -> BUILD-2 Fix + Verify (loop internally until verifications green)
  -> PLAN-3 Docs Gap [SKIP if no docs/] -> SOFT GATE -> BUILD-3 Apply Docs
  -> PLAN-4 Knowledge Layer [SKIP 4a if no graphify-out/ or skill; 4b if no wiki or skill]
     -> BUILD-4 4a: graphify regen + 4b: llm-wiki ingest
  -> PLAN-5 Commit Plan [SKIP if no git/GH remote] -> SOFT GATE
     -> BUILD-5 Push + PR (branch, N commits, push, gh pr create --draft)
  -> PLAN-6 Triage [SKIP if no open issues] -> SOFT GATE
     -> BUILD-6 Close + Comment (gh issue close x N, comment x M)
  -> END
```

Phases 1-2 split the diagnose->fix pair: PLAN-1 produces the plan, BUILD-2
executes it (HARD gate between). There is no BUILD-1 or PLAN-2. Phases 3-6
are each their own plan/build pair.

### Transitions and guards

| From | To | Guard | Trigger |
| ---- | -- | ----- | ------- |
| START | Pre-flight | (always) | User invokes skill |
| Pre-flight | PLAN-1 | Pre-flight summary reported | Auto |
| PLAN-1 | BUILD-2 | User affirmative | HARD gate |
| BUILD-2 | PLAN-3 | All PLAN-1 criteria met OR fallback ack | Auto-chain |
| PLAN-3 | BUILD-3 | No open question | Auto (SOFT gate) |
| PLAN-3 | (skip) | `docs/` missing or empty | Skip-to-next |
| BUILD-3 | PLAN-4 | Build summary emitted | Auto-chain |
| PLAN-4 | BUILD-4 | (always when reached) | Auto |
| PLAN-4 | (skip 4a) | No `graphify-out/` or no graphify skill | Skip sub-step |
| PLAN-4 | (skip 4b) | No wiki or no llm-wiki skill or no durable insights | Skip sub-step |
| PLAN-4 | (skip) | Both 4a and 4b skipped | Skip-to-next |
| BUILD-4 | PLAN-5 | Build summary emitted | Auto-chain |
| PLAN-5 | BUILD-5 | No open question or user answered | Auto (SOFT gate) |
| PLAN-5 | (skip) | Not in git repo or no GH remote | Skip-to-next |
| BUILD-5 | PLAN-6 | Build summary emitted | Auto-chain |
| PLAN-6 | BUILD-6 | No open question or user answered | Auto (SOFT gate) |
| PLAN-6 | (skip) | `gh issue list --state open` empty | Skip-to-END |
| BUILD-6 | END | All planned closes/comments applied | Auto |

### Invariants

1. **Single conversation context** -- no forks. In Mode B the orchestrator stays in the main conversation and threads context into each subagent.
2. **Plan output ends with structured artifact + decision point** -- tables over prose.
3. **Build agent never escalates back to plan for the same scope** -- failures loop internally.
4. **Karpathy principles within each phase** -- assumptions in plan, surgical edits in build, verifiable criteria as goals.
5. **Each phase has at most one companion skill** bound to it.

---

## 2. Per-Phase Prompt Shapes

### 2.1 User prompt shape

```
<imperative verb> <action> [on @artifact] [using <skill-name> skill]
```

The orchestrator extracts: **Intent** (drives which phases are needed), **Artifact reference** (`@docs`, `@graphify-out`, a URL), **Skill invocation** (trigger to load a companion skill).

### 2.2 Plan-phase output shape

Five mandatory sections:

```markdown
## Plan: <phase title>

### Findings
<structured table or matrix -- root causes x fixes, docs x gaps, files x commits, issues x actions>

### Assumptions (per karpathy guidelines)
- Assumption: <statement>

### Success Criteria
- [ ] <verifiable outcome -- checkable by a single command>

### Skill Principles Applied
<if a companion skill was loaded, brief note>

### Next Step
<HARD gate: yes/no question | SOFT gate with open question: explicit question | otherwise: "Proceeding to BUILD-N...">
```

### 2.3 Build-phase behavior shape

1. Re-read plan from context (or from orchestrator's prompt).
2. Materialize as a goal list -- one item per action, plus a final verification item.
3. Execute sequentially, updating statuses.
4. On failure: diagnose, surgical fix, retry. Do NOT escalate to plan.
5. Emit summary block:

```
## Build Summary
- Files changed: <list>
- Verifications: <test counts, exit codes, etc.>
- State: <what's true now that wasn't before>
```

### 2.4 Cross-phase handoff signal

The build summary block triggers the next phase. The orchestrator recognizes it and transitions to plan mode, announcing the transition.

---

## 3. Failure and Loop Patterns

### 3.1 Internal build loops (no plan re-entry)

```
FAIL -> read failure output -> diagnose -> surgical fix -> retry -> (PASS | FAIL)
                                                                  |         |
                                                                  v         v
                                                              continue   loop back
```

Example (from the reference session):

| Iteration | Test result | Diagnosis | Fix applied |
| --------- | ----------- | --------- | ----------- |
| 1 | 62/70 passing (8 failures) | Read failing test logs in parallel | 8 surgical test edits |
| 2 | 66/70 passing (4 failures) | Inspected docker exec output | env-var check; lenient assertions |
| 3 | 66/70 passing (still 4) | `pgrep` returned wrong PID | `get_gateway_pid()` helper |
| 4 | 70/70 passing | -- | -- |

Three iterations of fix-and-retry, never escalating back to plan.

### 3.2 When to escalate back to plan

Only when: (1) user issues a new intent requiring fresh investigation; (2) plan was fundamentally wrong (rare -- surface explicitly); (3) 3+ iterations on the same failure without progress -- stop and ask.

On mid-build new intent: complete or abort the current atomic operation cleanly, emit a final summary, acknowledge the new intent.

### 3.3 Common failure categories

| Failure type | Example | Response |
| ---- | ------- | -------- |
| Test failure | `bash tests/run.sh` exits non-zero | Read logs, surgical fix, retry |
| Build failure | `npm run build` exits non-zero | Read compile errors, fix, retry |
| Command not found | `gh: command not found` | Check `gh --version`; ask user to install |
| Auth failure | `gh: authentication required` | `gh auth status`; ask user to authenticate |
| Permission denied | `git push` rejected | Check remote, branch protection; ask user |
| Plan-fundamentally-wrong | Fix doesn't address the real root cause | Stop, surface explicitly, re-plan |

---

## 4. Compression Awareness

Long workflows may cross the harness's context window limit. The harness handles compression (opencode DCP, Claude Code auto-compact).

### 4.1 Compression boundaries are phase boundaries

Compression ideally happens between phases. The topic name should reflect the concluded phase:

| Compression topic | Phase concluded |
| ----------------- | --------------- |
| "Issues analysis and fix plan" | PLAN-1 |
| "Implementation round 1" | BUILD-2 |
| "Issue fixes and docs analysis" | BUILD-3 |
| "Docs sync and graphify update" | BUILD-4 |
| "Commit and PR" | BUILD-5 |
| "Issue triage and close" | BUILD-6 |

### 4.2 Mid-phase compression

If compression occurs during a build, re-read the goal list (survives compression) and the most recent build summary, then continue from the next incomplete item.

### 4.3 Summary blocks as recovery anchors

The build summary block is the recovery anchor. Even if the entire plan output is compressed away, the summary has enough state (files changed, criteria met) for the next phase to proceed.

---

## 5. Cross-References

- [SKILL.md](../SKILL.md) -- Main skill, the 6-phase lifecycle and approval gates
- [plan-build-primitives.md](plan-build-primitives.md) -- CLI-level plan/build mechanics for delegated execution mode
- [opencode-cli-reference.md](opencode-cli-reference.md) -- Complete `opencode run` flag reference
- [worked-example.md](worked-example.md) -- Worked example and subagent fan-out rules
- [model-tiers.md](model-tiers.md) -- Model tier assignments per phase
- [pitfalls.md](pitfalls.md) -- Consolidated pitfalls from real sessions
