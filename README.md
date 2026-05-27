# skills-organizer

Claude Code skill for scanning, auditing, and consolidating skills directories.

## What it does

- Scans `~/.claude/skills/` and `~/.agents/skills/` 
- Classifies entries (symlinks, real dirs, orphan files, empty dirs, broken links)
- Presents an **interactive migration checklist** for user confirmation before any changes
- Executes consolidation: migrates directories, creates symlinks, cleans up orphans
- Produces a clean before/after summary

## Architecture after consolidation

```
~/.agents/skills/    ← Canonical home (all real skill directories)
~/.claude/skills/    ← Symlink-only directory pointing to ~/.agents/skills/
```

## Install

```bash
# Clone into ~/.agents/skills/
git clone https://github.com/phoenixsun2001/skills-organizer.git ~/.agents/skills/skills-organizer

# Create symlink so Claude Code discovers it
ln -s ~/.agents/skills/skills-organizer ~/.claude/skills/skills-organizer
```

## Usage

Just mention "organize skills", "clean up skills directory", or "skills目录整理" in Claude Code — the skill triggers automatically.
