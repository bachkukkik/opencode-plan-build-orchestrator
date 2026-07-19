# Pitfalls Reference

Pitfalls extracted from real sessions running the 6-phase plan-build-orchestrator.
Each entry follows: **Title** -- Symptom -- Fix pattern -- Verification.

---

## Shell Scripting

### S1. Tools redact `$variable` in shell scripts

- **Symptom:** `patch`/`write_file`/`read_file` silently replaces `$key`, `$token`, `$secret` with `***`, breaking quoting and causing `syntax error near unexpected token`.
- **Fix:** After writing/patching a shell script, run `bash -n <file>`. For sensitive-looking vars, use less sensitive names (`$zen_api_key`) or `write_file` instead of `patch`. When delegating to subagents, warn them explicitly about redaction.
- **Verify:** `bash -n <file>` passes; `od -c` shows real variable bytes.

### S2. Display-only redaction (phantom -- file is FINE)

- **Symptom:** `read_file`/terminal output shows `***` for shell vars that look sensitive, but actual file bytes on disk are correct. Subagents see `***`, assume file is broken, and "fix" it -- introducing a real bug.
- **Fix:** Before patching `***`, check actual bytes: `sed -n '<line>p' <file> | od -c | head -5`. If `od -c` shows real var name, do NOT patch. Instruct subagents: "verify with `od -c` before attempting a fix."
- **Verify:** `od -c` output matches expected variable names.

### S3. Subagents may corrupt shell scripts with Unicode

- **Symptom:** Subagents editing docs violate scope and edit adjacent `.sh` files, introducing em-dashes, smart quotes, or non-breaking spaces that break bash parsing.
- **Fix:** Instruct subagents explicitly: "Do NOT modify any non-docs files (.sh, .yml, .bats, .py)." After subagent completion: `git diff --name-only | grep '\.sh$' | xargs bash -n` and `grep -P '[^\x00-\x7F]' <file>`.
- **Verify:** All shell scripts in diff pass `bash -n`; no non-ASCII in `.sh` files.

---

## Docker

### D1. Prefer Dockerfile build-time patches over entrypoint runtime patches

- **Symptom:** Runtime patches in entrypoint.sh silently skip because target files don't exist yet (timing/race conditions).
- **Fix:** Use standalone Python scripts in Dockerfile (`COPY fix.py /tmp/ && RUN python3 /tmp/fix.py && rm /tmp/fix.py`). Script should exit 0 on "file not found." For runtime patches (last resort), place AFTER `wait_for_port`.
- **Verify:** `docker compose build` + runtime check that patched artifact exists.

### D2. `/apptoo/` vs `/app/` build-time path gotcha

- **Symptom:** Build-time patches targeting `/app/` silently no-op because files are at `/apptoo/` (staging dir) at build time.
- **Fix:** Patch `/apptoo/` at build time; runtime rsync propagates patched files to `/app/` automatically. When delegating, explain the path convention explicitly.
- **Verify:** `docker exec <cid> ls /app/<patched-file>` after build.

### D3. Root-created directories block non-root services (PermissionError)

- **Symptom:** Container crash loop: `PermissionError: [Errno 13] Permission denied` on log/config directories. `ls -ld` shows `root:root` ownership.
- **Fix:** After every `mkdir -p` for dirs a non-root service writes to, add `chown "${SERVICE_USER}:${SERVICE_USER}" <dir>`. For `/tmp/` files persisting across restarts, add `rm -f` before creation. Use separate filenames for shell redirects vs app handlers.
- **Verify:** `docker exec <cid> ls -ld ~/.hermes/logs` shows service user ownership.

### D4. Docker Compose volume paths do not expand `~`

- **Symptom:** Volume mount fails silently or errors; container gets empty anonymous volume or fails to start.
- **Fix:** Use absolute paths in defaults, or require env vars set in `.env` with absolute values. Prefer: `# - ${HERMES_WIKI_VOLUME:-/dev/null}:/home/user/wiki` (commented out, user sets it).
- **Verify:** `docker compose config` shows expanded absolute paths, no literal `~`.

### D5. Docker Compose `ports:` commented out breaks CI health tests

- **Symptom:** E2E tests curl `localhost:PORT` for health checks but `ports:` is commented out in base compose file.
- **Fix:** Add `docker-compose.ci.yml` override that publishes ports. Test scripts auto-include it when the file exists.
- **Verify:** CI test run passes health check assertions.

### D6. Docker build+health can exceed delegate_task timeout

- **Symptom:** Build+verify task times out at 600s ceiling with no useful output; parent can't tell if build succeeded.
- **Fix:** Split into separate tasks: T1a (build only, 300s) and T1b (test only, 300s). Or have parent run the build directly and delegate only the test.
- **Verify:** Each sub-task completes within its timeout budget.

### D7. Chromium CDP unreachable from host inside Docker

- **Symptom:** Published port 9222 accepts TCP but Chromium resets the connection.
- **Fix:** Add `--remote-debugging-address=0.0.0.0` to Chromium launch command (in addition to `--remote-debugging-port=9222`). Publish port 9222 in CI compose override.
- **Verify:** `curl -sf http://localhost:9222/json/version` from host returns CDP info.

---

## Git/GitHub

### G1. GitHub API redacts `${{ secrets.X }}` in workflow files

- **Symptom:** Reading `.github/workflows/*.yml` via `gh api`/`gh pr diff`/`git show` replaces `${{ secrets.NAME }}` with `***`. Writing it back breaks the workflow.
- **Fix:** Always read workflow files from local filesystem (`read_file`, `cat`). Use targeted `patch` on specific lines rather than rewriting whole files.
- **Verify:** `grep 'secrets\.' <workflow-file>` shows intact references.

### G2. Draft PRs cannot be merged directly

- **Symptom:** `gh pr merge` fails with "Pull Request is still a draft."
- **Fix:** Call `gh pr ready <number>` first, then `gh pr merge`.
- **Verify:** `gh pr view <number> --json isDraft` returns `false`.

### G3. `.gitignore` patterns block new directories from tracking

- **Symptom:** New directories (e.g., `scripts/lib/`) show as ignored by `git status`. Python-template `.gitignore` often includes broad patterns like `lib/` matching at any depth.
- **Fix:** Add whitelist negation pattern (e.g., `!path/to/specific/lib/`) before the broader ignore pattern in `.gitignore`.
- **Verify:** `git status <new-dir>` shows files as tracked (not ignored).

---

## Subagents

### SA1. Subagents may "fix" correct paths to incorrect ones

- **Symptom:** Subagent encounters an unusual path (e.g., `/apptoo/`) and "helpfully corrects" it to a more conventional one, breaking build-time vs runtime conventions.
- **Fix:** When delegating, explain WHY the path is what it is. After completion: `git diff | grep -E '^[+-].*path.*='`. Revert and test original before assuming subagent was right.
- **Verify:** No unexpected path changes in diff.

### SA2. Subagents may corrupt shell scripts with Unicode

- **Symptom:** (See S3 above.)
- **Fix:** Instruct subagents to stay in scope. Post-completion validation with `bash -n` and non-ASCII grep.
- **Verify:** All `.sh` files in diff pass syntax checks.

---

## Patch Tool

### P1. `***` redaction has two distinct surfaces

- **Symptom:** Confusing tool-layer redaction (file corrupted) vs display-only redaction (file fine, display shows `***`). Wasted patches "fixing" correct files.
- **Fix:** Always verify with `od -c` before patching `***`. See S1 (tool redaction) and S2 (display-only) above for specific fixes.
- **Verify:** `od -c` confirms whether file bytes are correct or corrupted.

### P2. `mode=patch` (V4A) is fragile on markdown tables

- **Symptom:** V4A multi-file patch misfires on markdown tables -- identical pipe-delimited rows cause ambiguous context matching. Result: duplicate rows inserted instead of replaced.
- **Fix:** For markdown table edits, prefer `mode=replace` with enough surrounding context to be unique (separator row + 1-2 sibling rows). Reserve `mode=patch` for code files with strong indentation anchors.
- **Verify:** Read file after edit; no duplicate table rows.

---

## Build/CI

### B1. Docker Compose project-name mismatch causes port collisions in bats tests

- **Symptom:** Restart/teardown tests fail with `Bind for 0.0.0.0:PORT failed: port is already allocated` despite test's own `down` succeeding. Two containers from different project names hold the same port.
- **Fix:** Before bringing up test container, tear down containers from both project names:
  ```bash
  docker compose "${COMPOSE_OPTS[@]}" down
  docker compose -f "$PROJECT_DIR/docker-compose.yml" -f "$PROJECT_DIR/docker-compose.ci.yml" down 2>/dev/null || true
  ```
- **Verify:** `docker ps -a --filter "name=<service>"` shows only one container.

### B2. Bats tests hitting the wrong container: check for duplicates

- **Symptom:** Tests assert unexpected state (e.g., "directory still exists" after removal). Test helper's `get_container()` returns stale container from a different compose project.
- **Fix:** `docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}" --filter "label=com.docker.compose.service=<svc>"`. If two containers, stop the stale one before re-running.
- **Verify:** Only one container for the target service label.

### B3. Tests for "known limitations" may flip after fixes

- **Symptom:** Test asserting a bug exists flips from pass to fail after the underlying bug is fixed.
- **Fix:** When committing a fix, grep test suite for the issue number or limitation description. Update matching tests to assert new behavior; rename to remove "KNOWN LIMITATION" from title.
- **Verify:** Full test suite passes after the fix.

### B4. Container-to-host LLM provider may be unreachable

- **Symptom:** Delegated task inside Docker container hangs until timeout (600s) with no output. LLM provider URL unreachable.
- **Fix:** Before delegating LLM-dependent tasks, verify: `docker exec <cid> curl -sf --max-time 5 <base_url>/models`. If unreachable, skip or warn user.
- **Verify:** Provider responds from inside container.

---

## Configuration

### C1. Entrypoint config generation must not reference files copied by later steps

- **Symptom:** Config block silently missing (e.g., `skills.external_dirs` absent from `config.yaml`). No error, no warning.
- **Fix:** Split config generation: `generate_config()` early for base config; `append_skills_external_dirs()` AFTER `ensure_agent()` copies source. Append function should be idempotent (`grep -q 'external_dirs'` to skip).
- **Verify:** `grep external_dirs config.yaml` returns match after boot.

### C2. Dockerfile cleanup steps must come AFTER extraction steps

- **Symptom:** `RUN rm -rf <dir>` placed before a consumer script silently breaks it. Build succeeds; feature missing at runtime.
- **Fix:** Grep Dockerfile for all references to the trimmed directory. Place `rm -rf` AFTER the last consumer. Verify with build + runtime check.
- **Verify:** Extracted artifact exists at runtime: `docker exec <cid> ls <artifact-path>`.

### C3. Attached file context may be stale

- **Symptom:** User attaches a file from a past session; agent plans changes for work already done. Wastes an entire plan-build cycle.
- **Fix:** During pre-flight, verify actual file: `wc -l <path>`, `git log --oneline -5 -- <path>`, `git merge-base --is-ancestor <commit> HEAD`. Surface in PLAN-1 assumptions: "Attached file represents current state / is stale."
- **Verify:** File on disk matches attachment line count and content.

---

## Knowledge Layer

### K1. graphify --update on docs-only changes may skip semantic re-extraction

- **Symptom:** After Phases 1-2 produce docs-only changes, `graphify --update` classifies changes as "code-only" and skips semantic re-extraction. Node count unchanged despite docs modifications.
- **Fix:** After `graphify --update`, compare node count against previous run. If unchanged despite docs changes, run full `/graphify .` to force re-extraction.
- **Verify:** Node count reflects the docs modifications.

### K2. Do not use llm-wiki as a codebase map

- **Symptom:** Every Python file ingested as an entity page; wiki bloats with structural content that belongs in graphify.
- **Fix:** llm-wiki is for editorial/synthetic content only (decision rationale, discovered constraints, postmortems). Use graphify for structural queries (imports, dependencies, communities).
- **Verify:** Wiki pages contain non-obvious information not reconstructable from source.

### K3. Do not write editorial content into `graphify-out/`

- **Symptom:** Hand-crafted analysis files in `graphify-out/` vanish on next `--update` run.
- **Fix:** Editorial content goes in the wiki (`$WIKI_PATH`). `graphify-out/` is fully regenerable from source.
- **Verify:** All editorial content lives under `$WIKI_PATH`, not `graphify-out/`.

### K4. Do not file a wiki page for every fix

- **Symptom:** Wiki fills with trivial entries (typo fixes, dependency bumps) that provide no lasting value.
- **Fix:** File only durable insights: rejected alternatives, discovered constraints, workarounds, domain terms, cross-module comparisons. Routine fixes are not durable insight.
- **Verify:** Each wiki page answers a "why" or "how did we decide" question not answerable from code.

### K5. Do not initialize a wiki mid-run without user consent

- **Symptom:** Wiki created as a side effect of a fix-and-PR run without user awareness of the long-term maintenance commitment.
- **Fix:** Wiki setup is deliberate. Skip wiki sub-step if no wiki exists; mention in pre-flight summary that llm-wiki was skipped (no wiki at path).
- **Verify:** No `$WIKI_PATH` directory created without explicit user instruction.

### K6. Do not re-derive structural knowledge in wiki pages

- **Symptom:** Wiki pages state "Module A imports Module B" -- content that will go stale when code changes.
- **Fix:** Structural knowledge belongs in graphify (auto-updates). Wiki pages should cite graph nodes for structural claims: `[[node:auth-middleware]]` and explain the "why."
- **Verify:** Wiki pages contain editorial context, not import/dependency listings.

### K7. Do not put the wiki inside the git repo by default

- **Symptom:** Wiki in repo duplicates source content, rots fast, and is agent-specific. Merge conflicts on editorial pages.
- **Fix:** Default wiki location is outside repo (`~/wiki` or `$WIKI_PATH`). Only track in-repo for shared team wikis with explicit maintenance plan. Add `wiki/raw/` to `.gitignore` if tracked.
- **Verify:** Wiki path is outside git worktree unless explicitly configured otherwise.

---

## OpenCode CLI

### O1. `--attach` requires a pre-existing session (v1.16+)

- **Symptom:** `opencode run --attach <url>` returns exit code 1 "Session not found" if no session exists on the serve side.
- **Fix:** Prefer `opencode run -m <model> --format json "<prompt>"` (direct execution) over serve+attach. Accept exit code 1 as valid alongside 0 and 124 (timeout).
- **Verify:** Delegation completes without "Session not found" error.

### O2. API verification from inside the container avoids auth/redaction issues

- **Symptom:** `curl` from host breaks due to `***` redaction of API keys in shell arguments.
- **Fix:** Write a self-contained Python script to `/tmp/`, `docker cp` into container, run there. Inside container, `urllib.request` reads key from config directly -- no shell escaping or redaction.
- **Verify:** API call succeeds from inside container.

---

*Total: 33 pitfalls across 9 categories. Consolidated from real plan-build-orchestrator sessions (shell, Docker, git/GitHub, subagents, patch tool, build/CI, configuration, knowledge layer, OpenCode CLI).*
