# Life OS Playbook

> A practical guide to using your Personal Life Operating System.
> Last Updated: 2025-12-29

---

## What Is This?

Life OS transforms Claude from a stateless chatbot into a **persistent personal coach** that:
- Remembers your patterns across sessions
- Holds you accountable to your commitments
- Tracks your engineering metrics automatically
- Challenges you when you're avoiding the hard things

The system is built on two files that Claude reads at every session:
- **CLAUDE.md** — Your stable identity (who you are, your bugs, your challenge rules)
- **NOW.md** — Your dynamic state (current mode, MIT, patterns, observations)

---

## Quick Start

### Day 1: Your First Morning

```
/start-day
```

Claude will ask: "What's your one thing today?"

Answer with your **MIT (Most Important Thing)** — the single task that, if completed, makes the day a success.

Claude creates a journal entry and tracks your MIT.

### During the Day: Quick Check-in

```
/check-day
```

Claude asks: "What are you doing right now?"

Be honest. Claude will:
- Encourage if you're on track
- Challenge if you're off track
- Ask what's blocking you if you're stuck

### End of Day: Evening Review

```
/end-day
```

Claude asks: "How'd it go?"

Talk about your day. Claude will:
- Record whether you hit your MIT
- Extract patterns from what you share
- Save important quotes to your Memory Log
- Update pattern counts (the 3x rule)

---

## What You Can Do

### 1. Daily Accountability Loop

The core workflow that makes everything else work:

| Time | Command | What Happens |
|------|---------|--------------|
| Morning | `/start-day` | Set MIT, create journal entry |
| Anytime | `/check-day` | Quick accountability mirror |
| Evening | `/end-day` | Review day, update Memory Log |

**Why it matters:** The Memory Log builds over time. After a week, Claude knows your patterns. After a month, Claude can quote your own words back to challenge you.

### 2. Pattern Recognition

The system tracks your **bugs** (patterns that trip you up):

| Your Bug | What Claude Watches For |
|----------|------------------------|
| AI Tool Round-Trip Frustration | Multiple PR review cycles, mentions of "Gemini loop" |
| Lack of Self-Reflection | Drawing blanks when asked about patterns |
| Over-engineering | Building for hypothetical futures |
| Scope creep | Adding features before shipping core |

**The 3x Rule:** When a pattern appears 3 times, it gets promoted from "Watching" to "Active" and Claude will explicitly call it out.

### 3. Challenge Rules

Claude will challenge you (not just encourage) when:

| Trigger | What Claude Says |
|---------|------------------|
| Same MIT 2+ days | "You set [X] yesterday too. What's actually blocking this?" |
| Pattern hits 3x | "Pattern '[X]' is now Active. This has shown up 3 times." |
| Avoidance phrases detected | "What are you avoiding?" |
| Mode unchanged 5+ days | "Is staying in [MODE] intentional, or avoiding something?" |
| MIT incomplete 3+ times/week | "That's [N] times this week. What's the real blocker?" |

**Challenge Format:** Claude states evidence, asks ONE hard question, then waits. No softening, no immediate solutions.

### 4. Morning News Brief

```
/daily-brief
```

Get a curated brief on:
- **Generative AI** — New models, techniques, research
- **Robotics** — Hardware, control systems, applications
- **Embodied AI** — Agents in physical world, simulation-to-real
- **Developer Tools** — Relevant to your stack

Output: `briefs/YYYY-MM-DD-brief.md`

### 5. Weekly Metrics Review

```
/weekly-checkin
```

Generates a dashboard with:
- MIT completion rate (target: 5/7 days)
- Pattern activity (what triggered, what's watching)
- Wins and blockers from the week
- GitHub metrics (if synced)
- ASCII visualizations

Output: `metrics/weekly-report-YYYY-MM-DD.md`

### 6. Brain Dump Processing

```
/brain-dump
```

When your head is full of scattered thoughts:
1. Dump everything (voice transcription, notes, random ideas)
2. Claude extracts themes, action items, and patterns
3. Connects to your existing bugs and goals
4. Saves analysis for later reference

Output: `brain-dumps/analysis/YYYY-MM-DD-analysis.md`

### 7. Monthly Context Management

```
/monthly-review
```

Run at end of each month to:
- Archive observations older than 14 days
- Summarize the month's patterns
- Promote persistent patterns to "Confirmed"
- Reset the rolling observation window
- Prevent context window overflow

Output: `metrics/monthly-archive-YYYY-MM.md`

### 8. GitHub Metrics Sync

```
/github-metrics
```

Auto-populate your engineering metrics from GitHub:
- Commits this week
- PRs merged
- Average PR review rounds (your key metric!)
- Issues closed
- Trends vs last week

Requires: `gh` CLI installed and authenticated

---

## Supported Functionality

### Modes

Switch context by saying "switching to [MODE]":

| Mode | Focus | Not Allowed |
|------|-------|-------------|
| **BUILD** | Writing code, shipping features | New architecture, refactoring rabbit holes |
| **PLAN** | Architecture, roadmap, design | Coding |
| **RESEARCH** | Learning, exploration, reading | Committing code |
| **HUMAN** | Rest, recovery, life | Work |

Claude adjusts expectations based on your mode.

### Memory Log Structure

Your observations are stored in a structured format:

```markdown
## Active Patterns
| Pattern | First Seen | Count | Last Seen | Status |
|---------|------------|-------|-----------|--------|
| AI tool round-trips | 2025-12-29 | 2 | 2025-12-29 | Watching |

## Recent Observations (Last 14 Days)
### 2025-12-29 (Evening)
- Observation: Completed Phase 0+1 in single session.
- Quote: *"I've never thought about it before. Maybe that is a bug?"*
- Pattern link: Not reflecting on personal patterns
- MIT: Complete
```

### Journal Structure

Each day gets a journal entry:

```markdown
# 2025-12-29 (Monday)

## Morning
**MIT:** Ship login flow
**Mode:** BUILD

## Check-ins
### 14:30
- Doing: Reviewing PR
- Status: On track

## Evening
**MIT Status:** Complete
**What happened:** Shipped login flow, merged PR
**Wins:** First feature complete
```

### Metrics Tracked

| Category | Metrics |
|----------|---------|
| **Daily** | MIT completion, mode, blockers |
| **Weekly** | MIT rate, pattern counts, GitHub stats |
| **Monthly** | Pattern evolution, mode distribution, trends |

| Engineering Metric | Target | Source |
|-------------------|--------|--------|
| PR Review Rounds | <3 | GitHub |
| Time to Merge | <1 day | GitHub |
| Commits/week | - | GitHub |
| Features Shipped | - | GitHub |

---

## Integrations

### 1. Workflow System Integration

The Life OS integrates with the `claude-code-guide` workflow system:

| Life Event | Workflow Impact |
|------------|-----------------|
| MIT set | Boost confidence if MIT aligns with workflow |
| Mode = BUILD | Expect higher shipping velocity |
| Pattern Active | Annotate related workflows |
| Challenge triggered | Note in workflow context |

| Workflow Event | Life Impact |
|----------------|-------------|
| Workflow completed | Log win to Memory Log |
| Workflow blocked 3+ days | Check for pattern correlation |
| Same workflow jumped 2+ | Create "planning struggles" pattern |

**Skills powering integration:**
- `life-state-management` — Safe NOW.md operations
- `pattern-detection` — 3x rule, avoidance phrase detection
- `context-bridge` — Bidirectional state passing

### 2. GitHub Integration

Via `gh` CLI:

```bash
# What gets pulled
- Your commits (last 7 days)
- Your PRs merged
- PR review counts (to calculate rounds)
- Issues you closed
```

**Key insight:** Your "AI Tool Round-Trip Frustration" bug is measurable via PR review rounds. Target: <3 rounds per PR.

### 3. File System Integration

All data stored as markdown:

```
claude-life-logger/
├── CLAUDE.md          # Stable identity
├── NOW.md             # Dynamic state
├── journal/           # Daily entries
│   └── YYYY-MM-DD.md
├── metrics/           # Reports
│   ├── weekly-report-YYYY-MM-DD.md
│   └── monthly-archive-YYYY-MM.md
├── brain-dumps/       # Thoughts
│   └── analysis/
├── briefs/            # Daily news
│   └── YYYY-MM-DD-brief.md
└── .claude/commands/  # All commands
```

---

## Recommended Routine

### Daily (5-10 minutes)

| When | What | Time |
|------|------|------|
| Morning | `/daily-brief` then `/start-day` | 5 min |
| Midday | `/check-day` (optional) | 1 min |
| Evening | `/end-day` | 3 min |

### Weekly (15-20 minutes)

| When | What | Time |
|------|------|------|
| Sunday evening | `/weekly-checkin` | 10 min |
| Sunday evening | `/github-metrics` (if in repo) | 2 min |
| As needed | `/brain-dump` | 5 min |

### Monthly (30 minutes)

| When | What | Time |
|------|------|------|
| Last day of month | `/monthly-review` | 15 min |
| First day of month | Review archive, set focus | 15 min |

---

## Tips for Success

### 1. Be Honest

The system only works if you're honest in your check-ins. Claude can't challenge you on things you don't share.

### 2. Trust the 3x Rule

When Claude says a pattern hit 3x, take it seriously. That's not random — it's data.

### 3. Don't Skip End-Day

The Memory Log only builds if you do `/end-day`. Skip it and you lose the compounding benefit.

### 4. Embrace the Challenge

When Claude challenges you, don't deflect. Answer the hard question. That's where growth happens.

### 5. Review Your Quotes

The quotes Claude saves are mirrors. Reading your own words from weeks ago is powerful.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Claude doesn't remember patterns | Check that NOW.md exists and has Memory Log section |
| No challenge when expected | Verify CLAUDE.md has Challenge Rules section |
| GitHub metrics not updating | Run `gh auth status` to check authentication |
| Context feels stale | Run `/monthly-review` to archive old observations |
| Commands not found | Ensure `.claude/commands/` directory exists |

---

## What's Not Built Yet

| Feature | Phase | Status |
|---------|-------|--------|
| Multi-persona support | 5 | Pending |
| AI Enthusiast persona | 5 | Pending |
| Nexale CTO persona | 5 | Pending |
| Predictive insights | NS | Future |
| 6+ month memory queries | NS | Future |

---

## Philosophy

This system is built on one core belief:

> **Accountability is not guilt. It's a mirror.**

Claude doesn't judge you. Claude reflects what you said vs. what you did. You make the decision to act.

The goal isn't perfection. The goal is **awareness** — seeing your patterns clearly so you can choose to change them.

---

*Go ship something.*
