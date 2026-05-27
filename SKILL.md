---
name: skills-organizer
description: Scan, audit, and consolidate Claude Code skills directories. Use this skill whenever the user mentions organizing skills, cleaning up skills directories, consolidating skills, scanning skills, or says their skills folder is messy/混乱. Also trigger when the user asks about skill directory structure, wants to find duplicate or orphaned skills, or needs to migrate skills between locations.
---

# Skills Organizer

Scan and consolidate Claude Code skills across `~/.claude/skills/` and `~/.agents/skills/`, producing a clean unified structure with everything in `~/.agents/skills/` as the canonical home and `~/.claude/skills/` as a pure symlink directory.

## Architecture Principle

```
~/.agents/skills/    ← Canonical home (all real skill directories live here)
~/.claude/skills/    ← Symlink-only directory (every entry points to ~/.agents/skills/)
```

This eliminates duplication, makes the source of truth unambiguous, and ensures all skills are discoverable by Claude Code.

## Workflow

### Phase 1: Scan and Audit

Scan both directories and categorize every entry:

1. List `~/.claude/skills/` — classify each entry as:
   - **Symlink** → follows to target (note if it points to `~/.agents/skills/` or elsewhere)
   - **Real directory** → a skill that lives only in `.claude/skills/`, needs migration
   - **Orphan file** → `.zip`, `.tar`, or other non-directory, non-symlink artifacts
   - **Empty directory** → directory with no files

2. List `~/.agents/skills/` — identify:
   - Skills that **have** a corresponding symlink in `~/.claude/skills/`
   - Skills that **lack** a symlink in `~/.claude/skills/` (unexposed to Claude Code)

3. Check symlink health:
   - Broken symlinks (target doesn't exist)
   - Symlinks pointing outside `~/.agents/skills/` (inconsistent)

Use these commands:
```bash
# Count and classify entries in .claude/skills/
cd ~/.claude/skills
echo "=== Symlinks ===" && find . -maxdepth 1 -type l | wc -l
echo "=== Real dirs ===" && find . -maxdepth 1 -type d -not -name '.' -not -path './.' | wc -l
echo "=== Regular files (orphans) ===" && find . -maxdepth 1 -type f
echo "=== Broken symlinks ===" && find . -maxdepth 1 -type l ! -exec test -e {} \; -print

# Find skills in .agents/skills/ missing symlinks in .claude/skills/
for d in ~/.agents/skills/*/; do
  name=$(basename "$d")
  if [ ! -e "$HOME/.claude/skills/$name" ]; then
    echo "MISSING SYMLINK: $name"
  fi
done
```

### Phase 2: Present Migration Checklist

**CRITICAL: Before making ANY changes, present the user with a numbered checklist of all proposed actions.** This is the interactive confirmation step. Group actions by type:

```
## Migration Checklist

### Skills to MIGRATE (move to ~/.agents/skills/ + create symlink)
1. gstack/              → ~/.agents/skills/gstack
2. web-access/          → ~/.agents/skills/web-access
...

### Symlinks to CREATE (skills in .agents/ not exposed to .claude/)
3. baoyu-image-gen      → symlink in ~/.claude/skills/
4. find-skills          → symlink in ~/.claude/skills/
...

### Items to DELETE (orphaned files, empty dirs, broken links)
5. ppt-translator.zip   (already extracted, orphan zip)
6. learned/             (empty directory)
...

### Items to KEEP as-is
- All symlinks pointing to ~/.agents/skills/ (healthy)
```

The user can then:
- Confirm all ("go ahead" / "执行")
- Select specific items to skip
- Ask questions about specific entries

**Do NOT execute any file operations until the user confirms the checklist.**

### Phase 3: Execute Confirmed Actions

Only after user confirmation, execute in this order:

1. **Delete orphans first** (safe, no dependencies)
   ```bash
   rm -v ~/.claude/skills/orphan-file.zip
   rmdir ~/.claude/skills/empty-dir
   ```

2. **Migrate real directories** to `~/.agents/skills/` and replace with symlinks
   ```bash
   cd ~/.claude/skills
   cp -r "skill-name" ~/.agents/skills/"skill-name"
   rm -rf "skill-name"
   ln -s ~/.agents/skills/"skill-name" "skill-name"
   ```
   Use `cp -r` + `rm -rf` rather than `mv` to avoid cross-filesystem permission issues on Windows.

3. **Create missing symlinks** for unexposed skills
   ```bash
   cd ~/.claude/skills
   for name in skill-a skill-b skill-c; do
     if [ ! -e "$name" ]; then
       ln -s ~/.agents/skills/"$name" "$name"
     fi
   done
   ```

4. **Fix broken symlinks** (if any found and confirmed)
   ```bash
   rm broken-symlink
   ln -s ~/.agents/skills/correct-name broken-symlink
   ```

### Phase 4: Verify

After all changes, run a final audit:

```bash
cd ~/.claude/skills
echo "Total entries: $(ls -1 | wc -l)"
echo "Symlinks: $(find . -maxdepth 1 -type l | wc -l)"
echo "Real dirs: $(find . -maxdepth 1 -type d -not -name '.' | wc -l)"
echo "Orphan files: $(find . -maxdepth 1 -type f | wc -l)"
echo "Broken symlinks: $(find . -maxdepth 1 -type l ! -exec test -e {} \; -print | wc -l)"

echo ""
echo "=== .agents/skills/ count ==="
ls -1 ~/.agents/skills/ | wc -l
```

Report the final state with a before/after summary table:

| Metric | Before | After |
|--------|--------|-------|
| `.claude/skills/` entries | X | Y |
| Orphan files | X | 0 |
| Empty dirs | X | 0 |
| Broken symlinks | X | 0 |
| Unexposed skills | X | 0 |

## Key Rules

- **Always ask before acting.** Phase 2 checklist must be presented and confirmed before any file operations in Phase 3.
- **Never delete skill directories from `~/.agents/skills/`** unless the user explicitly requests it. The goal is consolidation, not removal.
- **Symlinks always point to `~/.agents/skills/`** — use absolute paths in symlinks for robustness.
- **Use `cp -r` + `rm -rf` not `mv`** — Windows filesystem permissions can block `mv` across directories.
- **Plugin-managed skills are out of scope** — skills from `~/.claude/plugins/marketplaces/` are managed by their respective plugins and should not be touched.
