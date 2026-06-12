# Shell Scripting Pitfalls for Container Entrypoints

Pitfalls encountered in real builds, applicable to any multi-file shell entrypoint architecture.

## Sourcing Order Silently Overwrites Functions

If multiple sourced files define the same shell function, the LAST-sourced file wins. A stub function in a later-sourced module will silently replace the real implementation from an earlier module.

**Real example:** `wiki-init.sh` defined no-op stubs for `append_skills_external_dirs()` and `append_browser_config()`, overwriting the real implementations in `config-hermes.sh` because `wiki-init.sh` was sourced after `config-hermes.sh`.

**Prevention:**
- Each function should be defined in exactly ONE module.
- If a module needs to call a function, it should source the defining module or rely on it being sourced earlier — never re-define it.
- Use `declare -f function_name` to verify which file defines a function during debugging.

## Skill Verification Must Skip Non-Skill Subdirs

When iterating skill directories to verify `SKILL.md` exists, skip known non-skill subdirectories: `references/`, `templates/`, `scripts/`, `assets/`. These are support files within a skill directory, not standalone skills.

```bash
for dir in "$SKILLS_DIR"/*/; do
    basename=$(basename "$dir")
    case "$basename" in
        references|templates|scripts|assets) continue ;;
    esac
    [ -f "$dir/SKILL.md" ] || echo "MISSING SKILL.md: $basename"
done
```

## printf Format Strings in Bash

When using `printf` to build log messages, ensure the format string and arguments match:

```bash
# WRONG — literal %s and %d appear in output
printf "Seeded %s skills\n"

# RIGHT
printf "Seeded %s skills\n" "$count"
```

A common mistake in refactoring: moving a variable into the format string instead of passing it as an argument.

## chown -R on Bind Mounts May Fail Silently

`chown -R user:group $DIR 2>/dev/null || true` swallows errors. When the target directory is a Docker bind mount from the host, chown may fail due to filesystem restrictions — but the `2>/dev/null` hides this. The only symptom is downstream PermissionError when the application tries to write.

**Prevention:**
1. Pre-create bind mount directories with correct permissions on the HOST before `docker compose up`
2. If chown is critical, log its exit code: `chown -R ... || warn "chown failed (may cause permission issues)"`
3. Prefer host-level fixes (chmod 777 on CI) over container-level chown for bind mounts
