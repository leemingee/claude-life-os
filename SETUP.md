# Setup Guide

Install the Life OS system to your local `~/.claude/` directory.

---

## Architecture

```
GitHub Repo (this repo)          Your Local Machine
─────────────────────            ──────────────────────

.claude/commands/    ──────►     ~/.claude/commands/
.claude/skills/      ──────►     ~/.claude/skills/
.claude/agents/      ──────►     ~/.claude/agents/
templates/           ──────►     ~/.claude/CLAUDE.md (customize)
                                 ~/.claude/NOW.md (customize)
                                 ~/.claude/life/journal/
                                 ~/.claude/life/metrics/
                                 ~/.claude/life/brain-dumps/
                                 ~/.claude/life/briefs/
                                 ~/.claude/workflows/registry.md
```

**The repo contains the system. Your `~/.claude/` contains your data.**

---

## Quick Install

### 1. Clone the repo

```bash
git clone https://github.com/[your-username]/claude-life-os.git
cd claude-life-os
```

### 2. Create ~/.claude structure

```bash
# Create directories
mkdir -p ~/.claude/commands/workflows
mkdir -p ~/.claude/commands/life
mkdir -p ~/.claude/skills
mkdir -p ~/.claude/agents
mkdir -p ~/.claude/workflows
mkdir -p ~/.claude/life/journal
mkdir -p ~/.claude/life/metrics
mkdir -p ~/.claude/life/brain-dumps
mkdir -p ~/.claude/life/briefs
```

### 3. Copy commands

```bash
# Life commands
cp .claude/commands/start-day.md ~/.claude/commands/life/
cp .claude/commands/check-day.md ~/.claude/commands/life/
cp .claude/commands/end-day.md ~/.claude/commands/life/
cp .claude/commands/setup-life.md ~/.claude/commands/life/
cp .claude/commands/daily-brief.md ~/.claude/commands/life/
cp .claude/commands/weekly-checkin.md ~/.claude/commands/life/
cp .claude/commands/brain-dump.md ~/.claude/commands/life/
cp .claude/commands/monthly-review.md ~/.claude/commands/life/
cp .claude/commands/github-metrics.md ~/.claude/commands/life/
cp .claude/commands/review-pr.md ~/.claude/commands/life/

# Workflow commands (if you have claude-code-guide)
# cp [path-to-claude-code-guide]/.claude/commands/workflows/* ~/.claude/commands/workflows/
```

### 4. Copy skills

```bash
cp .claude/commands/life-state-management.md ~/.claude/skills/
cp .claude/commands/pattern-detection.md ~/.claude/skills/
cp .claude/commands/context-bridge.md ~/.claude/skills/
```

### 5. Initialize your identity

```bash
# Copy templates
cp templates/CLAUDE.template.md ~/.claude/CLAUDE.md
cp templates/NOW.template.md ~/.claude/NOW.md

# Edit with your info
nano ~/.claude/CLAUDE.md
nano ~/.claude/NOW.md
```

### 6. Initialize workflow registry

```bash
cat > ~/.claude/workflows/registry.md << 'EOF'
# Global Workflow Registry

## Active Workflows

| ID | Project | Repo Path | Checkpoint | Subtask | Started | Updated |
|----|---------|-----------|------------|---------|---------|---------|

## Completed Workflows

| ID | Project | Repo Path | Completed | Duration |
|----|---------|-----------|-----------|----------|
EOF
```

---

## First Run

After setup, run:

```
/setup-life
```

This will guide you through a 5-minute interview to customize your CLAUDE.md and NOW.md.

Or manually edit the templates you copied to ~/.claude/.

---

## Directory Reference

### ~/.claude/ (Your Private Data)

| Path | Purpose |
|------|---------|
| `CLAUDE.md` | Your stable identity (bugs, drivers, challenge rules) |
| `NOW.md` | Your dynamic state (mode, MIT, patterns, observations) |
| `commands/life/` | Life OS commands |
| `commands/workflows/` | Workflow commands (optional) |
| `skills/` | Shared skills |
| `agents/` | Code reviewers |
| `workflows/registry.md` | Global workflow tracking |
| `life/journal/` | Daily entries |
| `life/metrics/` | Weekly reports |
| `life/brain-dumps/` | Processed thoughts |
| `life/briefs/` | Daily news briefs |

### This Repo (The System)

| Path | Purpose |
|------|---------|
| `.claude/commands/` | Command definitions (copy to ~/.claude/) |
| `templates/` | CLAUDE.md and NOW.md templates |
| `docs/` | Implementation plans and specs |
| `PLAYBOOK.md` | User guide |
| `STORY.md` | The narrative |
| `SETUP.md` | This file |

---

## Updating

When you pull updates from the repo:

```bash
git pull

# Re-copy any updated commands
cp .claude/commands/*.md ~/.claude/commands/life/
```

Your personal data in ~/.claude/CLAUDE.md, ~/.claude/NOW.md, and ~/.claude/life/ is never overwritten.

---

## Uninstall

To remove:

```bash
# Remove commands and skills (keeps your data)
rm -rf ~/.claude/commands/life/
rm ~/.claude/skills/life-state-management.md
rm ~/.claude/skills/pattern-detection.md
rm ~/.claude/skills/context-bridge.md

# To remove everything including your data (careful!)
rm -rf ~/.claude/
```

---

## Verification

After setup, verify with:

```bash
# Check structure exists
ls ~/.claude/

# Should show:
# CLAUDE.md  NOW.md  commands/  skills/  agents/  workflows/  life/

# Check commands are accessible
ls ~/.claude/commands/life/

# Should show:
# start-day.md  check-day.md  end-day.md  ...
```

---

## Troubleshooting

**Commands not found?**
- Ensure commands are in `~/.claude/commands/life/` or `~/.claude/commands/`
- Claude Code reads from `~/.claude/` automatically

**Templates not customized?**
- Run `/setup-life` for guided interview
- Or manually edit `~/.claude/CLAUDE.md` and `~/.claude/NOW.md`

**Permissions error?**
```bash
chmod -R 755 ~/.claude/
```

---

## What's Next

1. Run `/start-day` tomorrow morning
2. Run `/check-day` during the day
3. Run `/end-day` in the evening
4. Run `/weekly-checkin` on Sunday
5. Watch patterns emerge in your Memory Log

See `PLAYBOOK.md` for the full usage guide.
