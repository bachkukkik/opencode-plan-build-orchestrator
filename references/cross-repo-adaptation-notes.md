# Cross-Repo Adaptation Notes

Concepts adapted from `425degree-developers/claudecode-plan-build-orchestrator`
(Claude Code variant) into our `opencode-plan-build-orchestrator` skill.

Source: https://github.com/425degree-developers/claudecode-plan-build-orchestrator

## Structural Comparison

| Aspect | Theirs (claudecode) | Ours (opencode) |
| ------ | ------------------- | --------------- |
| Files (markdown) | 7 | 17 |
| Total lines | ~1,176 | ~2,396 |
| Harness target | Claude Code CLI | Harness-agnostic (opencode, Hermes, any) |
| Unique files | claude-code-cli-reference | pitfalls, model-tiers, worked-example, hermes-delegate-task-waves, docker-stack-issue-investigation, hermes-skill-loading-in-containers, shell-scripting-pitfalls |

## Concepts Adapted (theirs -> ours)

| Concept | Source file | Target file | What we changed |
| ------- | ----------- | ----------- | --------------- |
| Decision framework | plan-build-primitives.md | plan-build-primitives.md | Added "when to plan vs build directly" and plan-round-by-complexity table |
| Orchestration loop | plan-build-primitives.md | plan-build-primitives.md | Added step-by-step pseudocode for the main agent loop |
| Context threading | plan-build-primitives.md | plan-build-primitives.md | Explained opencode session persistence vs Hermes delegate_task blank-slate |
| Prompt design rules | SKILL.md | plan-build-primitives.md | One concern per call, no hand-typed large artifacts, explicit context threading |
| Lean worker concept | claude-code-cli-reference.md | opencode-cli-reference.md + plan-build-primitives.md | Flag rationale table for headless opencode delegation (--model, --pure, --format json, --dir, --variant) |
| Claude Code CLI delegation (Mode D) | claude-code-cli-reference.md | claudecode-cli-reference.md | Mapped plan/build to `--permission-mode plan`/`acceptEdits`, session resume via JSON `session_id`, lean worker rules for `claude -p` |
| Model tier enforcement | agents/*.md YAML frontmatter | agents/plan.md + agents/build.md | Added HTML-comment metadata block + inline recommended tier text |
| Large artifacts rule | SKILL.md | hermes-delegate-task-waves.md | "Never ask workers to hand-type fixtures; use generator scripts" |

## Our Unique Strengths (not in theirs)

- Consolidated pitfalls reference (33 pitfalls, 9 categories)
- Hermes delegate_task wave decomposition with parallel patterns
- Docker/infrastructure knowledge (3 dedicated files)
- Knowledge layer repo placement + Docker integration
- Pre-validate destructive patches safeguard
- Attached-file staleness pre-flight check
- Harness-agnostic design (not coupled to any single CLI)
- Model tiers with per-mode application and cost tradeoffs

## Their Unique Strengths (not yet adapted)

- YAML frontmatter as machine-readable agent definition (Claude Code consumes this natively)

(Adapted since: `--resume` session continuation with full flag re-passing now
lives in `claudecode-cli-reference.md` + `opencode-cli-reference.md`; subagent
fan-out with concrete batch sizes in `worked-example.md`.)

## Design Decisions

1. **HTML comments over YAML frontmatter** for agent metadata -- Hermes doesn't
   consume YAML frontmatter from agent files; HTML comments signal "informational"
   without implying parser support.

2. **Compact advanced patterns** into prose descriptions rather than full code
   examples -- saves lines, and the multi-round planning example already shows
   the core session continuation pattern.

3. **Lean worker as a cross-cutting concern** -- appears in both opencode-cli-reference.md
   (flag reference) and plan-build-primitives.md (execution context), so agents
   encounter it regardless of entry point.

4. **Model selection table in plan-build-primitives.md** rather than only in
   model-tiers.md -- puts the decision at the point of invocation, not in a
   separate lookup file.
