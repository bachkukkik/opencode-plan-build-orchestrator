# Model Tiers per Phase

Match the model to the cognitive load of the phase. Reasoning-heavy diagnosis
gets the strongest model; execution against an approved plan does not. This
keeps cost proportional to actual reasoning demand.

## Tier Assignments

| Tier     | Phases                 | Why                                                                  |
|----------|------------------------|----------------------------------------------------------------------|
| Strong   | PLAN-1, PLAN-6         | Requirements analysis and root-cause diagnosis. Getting these wrong wastes the whole pipeline. Triage is diagnosis, not bookkeeping. |
| General  | BUILD-2/3/4, PLAN-3/4  | The plan already did the thinking; execution targets explicit, verifiable criteria. Gap matrices (PLAN-3/4) are derived from Phase-1 output. |
| Weakest  | PLAN-5, BUILD-5/6      | Pure git/gh mechanics (commit breakdown, push, draft PR, issue close/comment) with single-command verification. |

### Tier to model mapping

The concrete model depends on your provider and subscription. Map tiers to
specific models via your opencode config or pass them inline:

| Tier     | Example models                                      |
|----------|-----------------------------------------------------|
| Strong   | `anthropic/claude-sonnet-4`, `openai/o3`, `google/gemini-2.5-pro` |
| General  | `anthropic/claude-sonnet-4`, `openai/gpt-4.1`      |
| Weakest  | `anthropic/claude-haiku-3.5`, `openai/gpt-4.1-mini` |

Use `opencode models [provider]` to discover what is available.

## Applying Tiers per Execution Mode

### Mode A: Harness-native (no model switching)

The agent uses whatever model the harness session was started with. There is no
per-phase model switching -- the agent works within its single model.

Guidance:
- If you can pick only one model, pick **General** tier. It handles all phases
  adequately; only PLAN-1/6 diagnosis benefits noticeably from Strong.
- Strong-tier-only sessions work everywhere but cost more on build phases that
  don't need it.
- Do not use Weakest-tier as the sole model: PLAN-1 output quality drops and
  cascades into bad builds.

### Mode B: opencode-delegated (pass --model per invocation)

Use the `--model` flag on each `opencode run` call to pin the tier per phase:

```bash
# PLAN-1: Strong (diagnosis)
opencode run --agent plan --model anthropic/claude-sonnet-4 \
  "Investigate the auth module and design a migration plan." \
  --dir /path/to/project

# BUILD-2: General (execution against approved plan)
opencode run --agent build --model anthropic/claude-sonnet-4 \
  -s <session_id> "Implement the plan."

# BUILD-5: Weakest (git mechanics)
opencode run --agent build --model anthropic/claude-haiku-3.5 \
  -s <session_id> "Commit changes, push branch, open draft PR."
```

Without `--model`, opencode uses the session's default model -- which may be
overpowered for build phases or underpowered for plan phases.

### Mode C: Hermes delegate_task waves

Pass the model in the `delegate_task` params. Each wave can target a different
tier:

```
# Wave 1: Strong-tier diagnosis (PLAN-1)
delegate_task:
  goal: "Diagnose root cause and produce Phase-1 plan..."
  model: "anthropic/claude-sonnet-4"
  toolsets: ["file", "terminal"]

# Wave 2: General-tier build (BUILD-2/3/4)
delegate_task:
  goal: "Implement the approved plan for files X, Y, Z..."
  model: "anthropic/claude-sonnet-4"
  toolsets: ["file", "terminal"]

# Wave 3: Weakest-tier git mechanics (BUILD-5/6)
delegate_task:
  goal: "Commit all changes, push, open draft PR..."
  model: "anthropic/claude-haiku-3.5"
  toolsets: ["terminal"]
```

If `delegate_task` does not support a model override, all subagents inherit
the orchestrator's model (same as Mode A guidance applies).

### Mode D: Claude Code-delegated (pass --model per invocation)

Use `--model` on each `claude -p` call. Prefer aliases -- exact ids drift.

```bash
# PLAN-1: Strong (diagnosis, read-only)
cd /path/to/project
SESSION=$(claude -p --permission-mode plan --model opus \
  --output-format json "Produce the Phase-1 plan." | jq -r '.session_id')

# BUILD-2: General (execution against approved plan)
claude -p --resume "$SESSION" --permission-mode acceptEdits --model sonnet \
  "Implement the plan."

# BUILD-5: Weakest (git mechanics)
claude -p --resume "$SESSION" --permission-mode acceptEdits --model haiku \
  "Commit changes, push branch, open draft PR."
```

| Tier | `--model` alias |
|------|-----------------|
| Strong (PLAN-1, PLAN-6) | `opus` |
| General (BUILD-2/3/4, PLAN-3/4) | `sonnet` |
| Weakest (PLAN-5, BUILD-5/6) | `haiku` |

Full flag reference: [claudecode-cli-reference.md](claudecode-cli-reference.md).

## Cost/Tier Tradeoff Guidance

**When to use Strong everywhere:**
- First run on a new codebase (diagnosis quality matters everywhere)
- Complex, multi-file refactor where even build phases need deep reasoning
- Budget is not a constraint

**When to strictly tier:**
- Batch processing multiple issues (cost compounds fast)
- Repetitive build phases against a well-defined plan
- CI/CD pipelines running unattended

**When to use General everywhere (safe default):**
- Mixed workload where you don't want to think about tiers
- General-tier models have improved enough that the Strong/General gap is small
- Weakest only for pure git operations; avoid for any code generation

**Rule of thumb:** A bad PLAN-1 from a weak model costs more in rework than
saving a few cents on the diagnosis call. Never downgrade PLAN-1 or PLAN-6.
