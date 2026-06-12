# Hermes Skill Loading Architecture in Docker Containers

How Hermes discovers, loads, and merges skills — critical for Docker deployments where built-in and custom skills must coexist.

## Skill Directory Resolution

Hermes uses `get_all_skills_dirs()` (from `agent/skill_utils.py`) which returns an ordered list:

1. **Local dir**: `~/.hermes/skills/` (always first, writable, new skills created here)
2. **External dirs**: from `config.yaml` → `skills.external_dirs` (read-only, scanned after local)

## Config: `skills.external_dirs`

```yaml
skills:
  external_dirs:
    - /home/hermeswebui/.hermes/hermes-agent/optional-skills
```

- Accepts a string or list of absolute paths
- Relative paths resolve against `HERMES_HOME`
- Duplicates and the local dir itself are silently skipped
- Directories that don't exist are skipped with a debug log

## Collision Resolution: Local Wins

From `agent/prompt_builder.py` (~line 1210):

1. Local skills are scanned first, names added to `seen_skill_names` set
2. External dirs scanned second — any skill whose `frontmatter_name` is already in `seen_skill_names` is **skipped**
3. Result: local skill always wins on name collision

This means: copy a built-in skill to `~/.hermes/skills/` to override it.

## Snapshot Caching

- The disk snapshot (`.skills_prompt_snapshot.json`) covers ONLY the local `~/.hermes/skills/` dir
- External dirs are scanned fresh on every agent startup (no snapshot)
- The snapshot is validated by mtime/size manifest — if local skills change, snapshot rebuilds
- Stale snapshots (from previous container runs on bind mounts) still work because external dirs bypass the snapshot

## Built-in Optional Skills Location

Hermes agent source ships `optional-skills/` with ~95 built-in skills across categories:
autonomous-ai-agents, blockchain, communication, creative, devops, dogfood, email, finance, gaming, health, mcp, migration, mlops, productivity, research, security, software-development, web-development

Detection path (from `hermes_constants.py`):
1. `HERMES_OPTIONAL_SKILLS` env var
2. Packaged data dir (wheel install path)
3. Fallback: `get_hermes_home() / "optional-skills"`

In Docker containers, the optional-skills live at `<HERMES_HOME>/hermes-agent/optional-skills/` (inside the agent runtime copy). This is NOT at `~/.hermes/optional-skills/` where the fallback looks. Must be explicitly added to `skills.external_dirs`.

## Pattern for Docker Compose Stacks

```bash
# In config generation (entrypoint):
local optional_skills_dir="${HERMES_HOME}/hermes-agent/optional-skills"
if [ -d "$optional_skills_dir" ]; then
    # Add to config.yaml:
    # skills:
    #   external_dirs:
    #     - /path/to/optional-skills
fi
```

Result: custom skills in `~/.hermes/skills/` (installed by install-skills.sh) + all built-in optional-skills visible to the agent. Custom overrides built-in on collision.
