# Docker Stack Issue Investigation Pattern

Distilled from hermes-x-opencode issue triage session (PR #34, issues #27-#31). This is a reusable investigation pattern for Docker-based agent stacks where multiple services share a container.

## Pattern: Compound Bug Decomposition

When multiple open issues share the same Docker container, they often share root causes. Instead of investigating each issue independently:

1. **Read ALL open issues** before investigating any single one. Group by service (WebUI, Gateway, OpenCode, networking).
2. **Check the container state first**: `docker compose ps`, health status, recent restarts (`docker inspect --format='{{.RestartCount}}'`).
3. **Check logs before anything else**: `docker compose logs --tail=200 | grep -iE 'error|fail|exception|timeout|connection|refused'`.
4. **Identify the DAG of causality**: In the hermes-x-opencode case, #31 (DNS) -> #27 (message drops) and #28 (config) -> #29 (attach fails). Fixing the roots fixes the leaves.

## Common Root Causes in Docker Agent Stacks

| Symptom | Likely Root Cause | Check Command |
|---------|-------------------|---------------|
| All messages silently dropped | LLM provider unreachable from container | `docker exec <cid> curl -sf --max-time 5 <base_url>/models` |
| Gateway crashes in loop | Agent can't reach LLM -> unhandled exception -> crash | Check `gateway-restart.log` for crash count |
| `opencode run` fails with ProviderModelNotFoundError | Root user has empty config (docker exec runs as root) | `docker exec <cid> cat /root/.config/opencode/opencode.jsonc` |
| `opencode run --attach` Session not found | Root's DB is separate from serve's DB | `docker exec <cid> ls /root/.local/share/opencode/` |
| `host.docker.internal` doesn't resolve | Missing `extra_hosts` in docker-compose.yml (vanilla Linux Docker) | `docker exec <cid> getent hosts host.docker.internal` |
| Free-tier opencode models return 401 | OPENCODE_API_KEY set but invalid; empty is better than wrong | Check `.env` for the key value |
| Gateway timeout on :8642, container restart loop | `mkdir` in entrypoint creates log dir as root; Python RotatingFileHandler (service user) gets PermissionError | `docker exec <cid> ls -ld ~/.hermes/logs` — if `root:root`, service can't write |
| `storepasswd: Permission denied` | Stale `/tmp/.vnc_passwd` from prior container start (overlayfs persists) | `docker exec <cid> ls -la /tmp/.vnc_passwd` — check owner/perm |

## Key Insight: Dual-User Container Pattern

When a Docker container runs services as a non-root user (e.g., `hermeswebui`) but `docker exec` runs as root:

- **Config files**: Root has its own `~/.config/` which is empty. Fix: copy or symlink from the service user's config.
- **Session DBs**: Root has its own `~/.local/share/`. Fix: symlink to the service user's data dir.
- **Environment variables**: Root inherits from `docker exec` env, not the container's process env. Use `docker exec` with explicit `-e` or `--user` flags.

## Key Insight: File Ownership in Dual-User Containers

When the entrypoint runs as root but services run as a non-root user (`hermeswebui`, UID 1000), any filesystem creation by root is invisible-wrong until the service tries to write:

1. **mkdir creates root-owned dirs** — `mkdir -p "${HERMES_HOME}/logs"` in the entrypoint creates `logs/` owned by `root:root`. Fix: `chown "${SERVICE_USER}:${SERVICE_USER}" "${HERMES_HOME}/logs"` immediately after.

2. **Shell redirects create root-owned files** — `nohup su user -c 'app' > file.log 2>&1 &` creates `file.log` as root. If the app also opens its own log handler on the same path (Python `RotatingFileHandler`), the handler gets `PermissionError`. Fix: use a different filename for the shell redirect (`app-stdout.log`) vs the app's own handler (`app.log`).

3. **Stale temp files from prior starts** — overlayfs persists `/tmp/` files between container restarts. `x11vnc -storepasswd` will fail with `Permission denied` on a stale `/tmp/.vnc_passwd`. Fix: `rm -f /tmp/.vnc_passwd` before creating it.

**Diagnostic sequence for "service won't start" in dual-user containers:**
```bash
# 1. Check if the service process exited immediately
docker logs <cid> 2>&1 | grep -E 'timeout|Permission|Error'

# 2. Check the service's own log (if it got far enough to write one)
docker exec <cid> cat /home/<serviceuser>/.hermes/logs/gateway.log

# 3. Check file ownership of dirs the service needs to write to
docker exec <cid> ls -ld /home/<serviceuser>/.hermes/logs
docker exec <cid> ls -la /home/<serviceuser>/.hermes/logs/
```

## Key Insight: DNS in Docker Networking

- Docker Desktop (macOS/Windows) auto-creates `host.docker.internal`.
- Vanilla Linux Docker does NOT. You must add `extra_hosts: ["host.docker.internal:host-gateway"]`.
- This is the #1 cause of "works on dev machine, breaks in CI/production."

## Key Insight: WebUI Provider Display vs Runtime

The Hermes WebUI's `api/providers.py:get_providers()` checks `api_key` and `${VAR}` expansion in values, but does NOT check `key_env`. If your custom provider uses `key_env: OPENAI_API_KEY` (no `api_key` field), the Settings page will show "Not configured" even though the provider works perfectly for chat. This is a display bug, not a runtime bug.

**Upstream status:** `nesquena/hermes-webui` as of v0.51.340 does NOT fix this. Related upstream issues: #2133 (same key_env gap in streaming.py, fixed), #1202 (OAuth display gap, fixed), #1814 (custom provider key resolution).

**Recommended fix: Dockerfile build-time patch.** Copy a standalone Python script into the image and RUN it at build time. The script patches the source file in-place. This is cleaner than runtime entrypoint patching (no timing issues, no async-race, survives container restarts).

**Critical path: `/apptoo/` vs `/app/`**: In the `ghcr.io/nesquena/hermes-webui` base image, the WebUI source lives at `/apptoo/`. At runtime, `hermeswebui_init.bash` rsyncs `/apptoo/` to `/app/`. At Dockerfile BUILD TIME, `/app/` does NOT exist — you MUST patch `/apptoo/api/providers.py`, not `/app/api/providers.py`. The runtime rsync then propagates your patched files to `/app/` automatically on every boot.

## Key Insight: Patch Ordering — Prefer Build-Time over Runtime

In Docker stacks where an init script populates `/app/` from a staging directory (`/apptoo/`):

```
# Dockerfile (BUILD TIME — preferred)
COPY scripts/fix-xxx.py /tmp/fix-xxx.py
RUN python3 /tmp/fix-xxx.py && rm /tmp/fix-xxx.py
# Patches /apptoo/ directly. The runtime rsync propagates to /app/.

# entrypoint.sh (RUNTIME — fragile, last resort)
wait_for_port 8787     <- WebUI ready, /app/ populated
>>> RUNTIME PATCHES HERE <<<  <- timing-sensitive, async-race-prone
```

**Prefer build-time Dockerfile patches over runtime entrypoint.sh patches.** Reasons:
- No timing issues (file exists in the image layer, not after async init)
- No async-race conditions (init hasn't started yet)
- Patch is idempotent (image layer is immutable)
- Subagents can't accidentally reorder or remove the patch
- Easy to remove when upstream fixes the issue (delete one Dockerfile line)

**Runtime patches are a last resort** for cases where the target file is generated dynamically (not present in the base image at all).

## Key Insight: Chromium CDP from Docker

For CDP access from the host to a Chromium instance running inside Docker:
1. Add `--remote-debugging-address=0.0.0.0` to Chromium launch flags (default is 127.0.0.1 only)
2. Publish port 9222 in docker-compose.ci.yml: `"${CHROME_CDP_PORT:-9222}:9222"`
3. Configure Hermes `browser.cdp_url` to point at the container (via localhost if port is published, or container IP)
4. Without the `0.0.0.0` flag, the host can connect to the port but Chromium resets the connection

## Key Insight: Playwright is NOT a Browser Capability Dependency

When evaluating browser dependencies for Hermes-based Docker stacks (vanilla-open-design, hermes-x-opencode, etc.), the browser human-loop capability uses **Chromium CDP** directly. Hermes Agent's browser tools (`browser_navigate`, `browser_click`, `browser_cdp`, etc.) all speak CDP -- they do NOT use Playwright.

Playwright is only relevant if you're writing browser-based E2E tests that launch their own Chromium instance. If a test file just uses `curl` or `docker exec`, it doesn't need Playwright. The `playwright-interactive` skill installed via `install-skills.sh` is an **OpenCode runtime skill** for interactive agent sessions, not a test dependency.

**Dead dependency audit pattern:** When investigating whether a dependency is actually needed, trace the full usage chain:

1. **CI workflow** -> which steps install/consume the dependency?
2. **Test runner** (`run.sh`) -> which test files are actually invoked?
3. **Test files** (`.bats`) -> which helpers/scripts do they call?
4. **Helpers** (`.py`, `.sh`) -> do they actually import/use the dependency?

If the chain breaks at any point (helper exists but never called, CI step exists but no test consumes it), the dependency is dead and can be removed.

**Real example:** vanilla-open-design had Playwright installed in CI (`pip install playwright` + `playwright install chromium`, ~200MB download, ~30-60s per run) but no test actually used it. The only test with a Playwright guard (`10-browser.bats`) just ran `curl`. The Playwright helper file (`od_webui.py`) was never invoked by any test runner or CI step. Removal saved CI time with zero functional impact.
