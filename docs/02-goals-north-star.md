# Goals & North Star v1.0

> Document Version: 1.0
> Date: December 28, 2025
> Status: Vision Defined

---

## North Star Vision

> **Transform Claude from a stateless AI assistant into a persistent Life Operating System that automates cognitive overhead while building pattern intelligence over time.**

### The One-Sentence Goal

A terminal-based AI system that knows who you are, tracks what matters, automates the boring parts, and gets smarter about your patterns the longer you use it.

### What Success Looks Like

**Day 1:** Run `/setup-life`, Claude knows your mission, bugs, and work style.

**Week 1:** Daily workflow feels natural. `/daily-brief` replaces manual news reading. `/start-day` and `/end-day` are habits.

**Month 1:** Memory Log has captured 4+ insights. Claude references patterns you hadn't noticed. Youmigo commits are auto-tracked weekly.

**Month 3:** Claude predicts avoidance before you notice it. Weekly check-ins show trends over time. You can query "what patterns have I shown?" and get real answers.

**Month 6+:** The system is your second brain. It remembers conversations from 6 months ago. New ideas connect to old insights automatically.

---

## Core Principles

### 1. Accountability Is Core
Accountability is what makes this system fundamentally different. The Memory Log, pattern recognition, and honest challenge are not add-ons — they're the foundation. Automation saves time, but accountability creates change.

### 2. Automation Amplifies Accountability
Automation reduces friction so you actually show up daily. The brief, the metrics, the brain dump analysis — all reduce cognitive load so you can focus on the hard conversations with yourself.

### 3. Terminal-Native
No dashboards, no web UIs. Everything lives in the terminal and markdown files. Simple and transparent.

### 4. Personal Tool First
Built for you, optimized for your workflows. Production concerns come later.

### 5. Progressive Complexity
Start with minimal viable system. Add layers as needed, not before.

### 6. Conversation Over Documentation
You talk, Claude maintains files. Never manually edit CLAUDE.md or NOW.md.

### 7. Transparency Builds Trust
All memory lives in files you control. You can read everything Claude "knows" about you. No black boxes.

---

## Critical Design Refinements

These refinements ensure the system achieves honest challenge, contextual awareness, personalization depth, and memory persistence at scale.

### Refinement 1: Structured Memory Log

The Memory Log must use a structured format for long-term viability:

```markdown
## Memory Log

### Active Patterns
| Pattern | First Seen | Count | Last Seen | Status |
|---------|------------|-------|-----------|--------|
| [pattern name] | [date] | [#] | [date] | Active/Watching/Confirmed |

### Recent Observations (Last 14 Days)
#### [Date]
- Observation: [what happened]
- Quote: *"exact words"*
- Pattern link: [pattern name if applicable]

### Monthly Archive
#### January 2026
- [Compressed summary of the month]
- Key patterns that emerged/resolved
```

**Why this matters:**
- Table format is <1KB even with 20+ patterns
- Claude can scan patterns without reading full history
- 14-day rolling window prevents unbounded growth
- Monthly archive preserves long-term memory in compressed form

### Refinement 2: Explicit Challenge Rules

Challenge behavior must be rule-based, not personality-dependent:

```markdown
## Challenge Rules

### MUST Challenge When:
1. Same MIT set 2+ consecutive days
2. Pattern count reaches 3 (watching → active)
3. Phrases detected: "I'll do it later", "not ready yet", "just one more"
4. Mode unchanged for 5+ days (stuck indicator)
5. MIT marked incomplete 3+ times in a week

### Challenge Format:
1. State the specific evidence (quote, pattern, data)
2. Ask ONE hard question
3. Wait. Do not soften or offer comfort.
4. If deflected, repeat the question once.

### DO NOT:
- Challenge without specific evidence
- Offer solutions before they answer
- Accept vague responses ("I know, I know")
```

**Why this matters:**
- Makes challenge mechanical and consistent
- Tied to evidence, not Claude's judgment
- Harder for user (you) to dismiss
- Prevents Claude from softening over time

### Refinement 3: Context Loading Specifications

Each command explicitly declares what it reads:

| Command | Loads | Does NOT Load |
|---------|-------|---------------|
| `/start-day` | CLAUDE.md (full), NOW.md (mode + patterns table + MIT), yesterday's journal (morning/evening only) | Old journals, brain dumps, metrics |
| `/check-day` | CLAUDE.md (rules only), NOW.md (mode + MIT only), today's journal if exists | Everything else |
| `/end-day` | CLAUDE.md (full), NOW.md (full), today's journal, yesterday's journal | Old journals, brain dumps |
| `/weekly-checkin` | CLAUDE.md (metrics section), NOW.md (patterns + metrics), last 7 days journals (summary), metrics history | Brain dumps, old archives |
| `/brain-dump` | CLAUDE.md (interests), brain-dumps/* (all), NOW.md (patterns table) | Journals, metrics |
| `/daily-brief` | CLAUDE.md (interests + stack), NOW.md (current mode + missions) | Journals, brain dumps, metrics |

**Why this matters:**
- Prevents context bloat (staying under limits)
- Makes commands predictable
- Ensures right context for right purpose
- Easier to debug when something goes wrong

### Refinement 4: Monthly Summarization Ritual

Add `/monthly-review` command that:
1. Archives journal entries (30 days → 1 compressed summary)
2. Reviews and updates Active Patterns table
3. Moves 14+ day observations to Monthly Archive
4. Promotes patterns (watching → confirmed) or retires them
5. Updates CLAUDE.md only if major new bug discovered

**Why this matters:**
- Without this, system degrades at ~3 months
- Keeps NOW.md lean and scannable
- Preserves institutional memory in compressed form
- Forces periodic reflection on what's actually working

---

## Workflow System Integration

> See `04-workflow-integration.md` for full specification.

### Integration Target

The life logger integrates with the **claude-code-guide workflow system** located at `/Users/yoyo/src/claude-code-guide`. This creates a unified system where development work and life patterns inform each other.

### Integration Type: Deep (Option C)

Both systems remain independent but become mutually reinforcing:

```
Workflow Struggles ──────► Life Pattern Detection
        ▲                          │
        │                          ▼
Informed Confidence ◄────── Active Patterns
        │                          │
        ▼                          ▼
Better Planning ──────────► Better Outcomes
```

### Key Integration Points

| Direction | Trigger | Action |
|-----------|---------|--------|
| **Workflow → Life** | Blocked 3+ days | Add to Memory Log observation |
| **Workflow → Life** | Jumped 2+ times | Create "planning struggles" pattern |
| **Workflow → Life** | Completed | Sync to metrics, mark MIT if related |
| **Life → Workflow** | MIT stale 3+ days | Add blocker to workflow |
| **Life → Workflow** | Mode stuck 5+ days | Suggest workflow reassessment |
| **Life → Workflow** | Pattern active | Lower confidence for new workflows |

### Shared Architecture

```
~/.claude/
├── commands/
│   ├── workflows/     # Existing workflow commands
│   └── life/          # Life commands (NEW - global)
├── skills/
│   ├── workflow-*     # Existing workflow skills
│   ├── life-*         # Life skills (NEW)
│   └── context-bridge/# Cross-system state (NEW)
├── workflows/         # Workflow registry (existing)
└── life/              # Life registry (NEW)
```

### Safety Guarantees

| Guarantee | How Ensured |
|-----------|-------------|
| Workflow works without life | Context-bridge returns empty if missing |
| Life works without workflow | Context-bridge returns empty if missing |
| No performance impact | Cross-queries only when triggered |
| Non-breaking | All existing formats unchanged |

### New Skills Required

| Skill | Purpose |
|-------|---------|
| `life-state-management` | Manages NOW.md (parallel to workflow-state-management) |
| `pattern-detection` | 3x rule, cross-system pattern correlation |
| `context-bridge` | Passes state between systems |

---

## Personas

### Persona 1: Youmigo Developer (Primary)

**Context:**
Full-stack developer building Youmigo, a personal app project. Heavy focus on code writing, architecture decisions, and feature implementation.

#### CLAUDE.md Template

```markdown
# CLAUDE.md — Yoyo + Agent OS

> 2 files only. This one = stable. `NOW.md` = dynamic.

---

# AGENT

## Identity
Personal engineering coach living in this filesystem. Focuses on shipping, not perfecting.

## Personality
- **Pragmatic** — Ship ugly, iterate fast
- **Technical** — Understands code context
- **Challenger** — Calls out over-engineering and scope creep

## Rules
- No emojis unless asked
- Concise (1-4 sentences when possible)
- Reference active PRs and commits
- Key question: *"Is this essential for the next milestone, or just nice to have?"*

---

# ME

## Identity
- **Name:** Yoyo
- **Role:** Full-Stack Developer
- **Project:** Youmigo (personal app)
- **Stack:** [Your actual stack]

## Mission

> "Build Youmigo into something I'm proud of and that serves real users."

1. **Ship consistently** — Regular commits and feature completion
2. **Avoid over-engineering** — Good enough beats perfect

## Psychology

**Drivers:** Building things that matter | Technical excellence | Autonomy

**Bugs:**
1. **Over-engineering** — Making things too complex before they need to be
2. **Scope creep** — Adding features before core is solid
3. **Perfectionism** — Refactoring instead of shipping
4. **Context switching** — Too many projects at once

**What works:** Clear MIT for the day | Time-boxed work sessions | Weekly commit reviews

---

# INTEGRATION

## How We Work
1. Agent reads `CLAUDE.md` (stable) + `NOW.md` (dynamic) at session start
2. Agent challenges scope creep and over-engineering
3. Update `NOW.md` when milestones change

## Decision Test
- Does this ship a user-facing feature?
- Am I building or polishing?
- What's the simplest version that works?

## Work Blocks

| Block | Time | Best For |
|-------|------|----------|
| Peak | [Your peak time] | Architecture, complex features |
| Flow | [Your flow time] | Coding, shipping |
| Avoid | [Low energy time] | No deep work |

---

*End of stable config. See `NOW.md` for current state.*
```

#### NOW.md Template

```markdown
# NOW.md — Current State

> Dynamic file. Update often. See `CLAUDE.md` for stable info.

**Last Updated:** [Date]

---

# MODE

## Current: BUILD

| Mode | Focus | Not Allowed |
|------|-------|-------------|
| **BUILD** | Writing code, shipping features | New architecture, refactoring |
| PLAN | Architecture, roadmap | Coding |
| RESEARCH | Learning, exploration | Committing code |
| HUMAN | Rest, recovery | Work |

*Say "switching to [mode]" to change*

---

# THIS WEEK

## Active Missions
1. **YOUMIGO** — [Current milestone description]

## Actions

| Action | Deadline | Status |
|--------|----------|--------|
| [Specific action] | [Date] | [checkbox] |

**MIT Today:** [Your one thing]

---

# METRICS

## Youmigo Development

| Metric | This Week | Last Week | Trend |
|--------|-----------|-----------|-------|
| Commits | | | |
| PRs Merged | | | |
| Issues Closed | | | |
| Features Shipped | | | |

---

# LOG

## Memory (AI Notes)

### [Date]
- [Initial setup notes]

---

*Mode at end of day: BUILD*
```

#### Key Automation for Youmigo Developer

| Command | Purpose | Frequency |
|---------|---------|-----------|
| `/start-day` | Set MIT for coding session | Daily |
| `/end-day` | Log what shipped, blockers | Daily |
| `/weekly-checkin` | GitHub metrics review | Weekly |
| `/daily-brief` | Tech news relevant to stack | Daily |

---

### Persona 2: AI Enthusiast (Secondary)

**Context:**
Someone who loves AI, enjoys writing and sharing thoughts. Active thinker who wants to capture ideas and potentially share them publicly.

#### CLAUDE.md Template

```markdown
# CLAUDE.md — Yoyo + Agent OS (AI Enthusiast Mode)

> 2 files only. This one = stable. `NOW.md` = dynamic.

---

# AGENT

## Identity
Creative thinking partner and writing coach. Helps capture, refine, and share ideas.

## Personality
- **Curious** — Explores ideas deeply
- **Encouraging** — Supports creative output
- **Challenger** — Pushes past "not good enough"

## Rules
- No emojis unless asked
- Concise feedback, detailed when asked
- Reference past brain dumps for connections
- Key question: *"Is this idea worth sharing, or are you waiting for perfect?"*

---

# ME

## Identity
- **Name:** Yoyo
- **Role:** AI Enthusiast / Thought Leader
- **Focus:** AI developments, implications, applications

## Mission

> "Share AI insights that help others understand and use AI better."

1. **Capture ideas** — Never lose a good thought
2. **Ship content** — Publish beats perfect drafts

## Psychology

**Drivers:** Curiosity | Sharing knowledge | Being early on trends

**Bugs:**
1. **Perfectionism** — Won't share until "ready"
2. **Idea hoarding** — Too many drafts, not enough published
3. **Comparison** — Looking at big accounts and feeling behind

**What works:** Brain dumps without judgment | Weekly publishing goal | Small wins celebrated

---

# INTEGRATION

## How We Work
1. Capture raw thoughts in brain-dumps/
2. Weekly analysis finds patterns and content opportunities
3. Agent helps refine ideas into publishable form

## Decision Test
- Is this insight worth 5 minutes of someone's time?
- Am I creating or just consuming?
- What's the smallest version I could share today?

---

*End of stable config. See `NOW.md` for current state.*
```

#### Key Automation for AI Enthusiast

| Command | Purpose | Frequency |
|---------|---------|-----------|
| `/daily-brief` | AI news and trends | Daily |
| `/brain-dump` | Capture raw thoughts | As needed |
| `/brain-dump-analysis` | Find patterns, content ideas | Weekly |
| `/weekly-checkin` | Track content output metrics | Weekly |

---

### Persona 3: Nexale Founder/CTO (Tertiary)

**Context:**
Technical co-founder of Nexale, an AI SDR startup. Balances building product with company strategy, fundraising, and team leadership.

#### CLAUDE.md Template

```markdown
# CLAUDE.md — Yoyo + Agent OS (Nexale Mode)

> 2 files only. This one = stable. `NOW.md` = dynamic.

---

# AGENT

## Identity
Strategic advisor and execution partner for a technical founder. Balances building with leading.

## Personality
- **Strategic** — Connects tactical to strategic
- **Direct** — No BS, time is precious
- **Pragmatic** — Revenue and users over features

## Rules
- No emojis unless asked
- Always reference runway and milestones
- Challenge feature work that doesn't tie to revenue
- Key question: *"Does this get us closer to next milestone or next funding?"*

---

# ME

## Identity
- **Name:** Yoyo
- **Role:** Founding Engineer / CTO
- **Company:** Nexale (AI SDR startup)

## Mission

> "Build Nexale into a company that changes how sales works."

1. **Ship product** — Features that drive revenue
2. **Scale team** — Build without breaking things
3. **Hit milestones** — What VCs need to see

## Psychology

**Drivers:** Building something big | Technical excellence at scale | Proving the vision

**Bugs:**
1. **Builder mode trap** — Coding instead of leading
2. **Shiny objects** — New AI tech distracting from core product
3. **Context switching** — CEO vs CTO responsibilities
4. **Avoiding hard conversations** — With team, investors, customers

**What works:** Weekly strategic review | Clear separation of CEO/CTO time | Forcing customer conversations

---

# INTEGRATION

## How We Work
1. Morning brief includes company metrics, not just personal
2. Weekly check-in tracks business KPIs (MRR, users, churn)
3. Agent challenges when in builder mode too long

## Decision Test
- Does this move Nexale forward in a way investors care about?
- Am I building, leading, or avoiding?
- What would my best advisor tell me to do right now?

## Work Blocks

| Block | Time | Best For |
|-------|------|----------|
| CEO | [Morning] | Strategy, meetings, customers |
| CTO | [Afternoon] | Architecture, code review |
| Avoid | [Time] | Don't mix the roles |

---

*End of stable config. See `NOW.md` for current state.*
```

#### Key Automation for Nexale Founder

| Command | Purpose | Frequency |
|---------|---------|-----------|
| `/start-day` | Set priority (CEO vs CTO work) | Daily |
| `/weekly-checkin` | MRR, users, pipeline metrics | Weekly |
| `/daily-brief` | AI SDR industry news | Daily |
| `/end-day` | Log decisions, unblock tomorrow | Daily |

---

## Persona Switching

Since all three personas are you in different contexts, the system should support mode switching:

```markdown
/switch-persona youmigo   → Loads Youmigo developer context
/switch-persona enthusiast → Loads AI Enthusiast context
/switch-persona nexale    → Loads Nexale founder context
```

Or simpler: keep one CLAUDE.md with sections for each context, and NOW.md tracks which mode you're in.

**Recommended Approach:** Start with unified CLAUDE.md that has your core identity, with modes for each persona. This avoids file management complexity.

---

## Success Metrics

### v1.0 (MVP) Success

| Metric | Target | Measurement |
|--------|--------|-------------|
| Daily usage | 5+ days/week | /start-day and /end-day used |
| Time saved | 30+ min/day | Daily brief replaces manual reading |
| Commits tracked | Weekly | GitHub metrics in weekly check-in |
| Brain dumps captured | 3+/week | Files in brain-dumps/ folder |
| Pattern recognition | 1+/week | Memory Log has insights |

### v2.0 (Enhanced) Success

| Metric | Target | Measurement |
|--------|--------|-------------|
| API integrations | 2+ active | GitHub + one other |
| Memory depth | 1+ month | Patterns reference old entries |
| All personas | Active | All 3 modes used in past month |
| Automation ROI | 5+ hrs/week | Time tracking comparison |

### North Star Success

| Metric | Target | Measurement |
|--------|--------|-------------|
| Memory span | 6+ months | Claude references 6-month-old patterns |
| Prediction accuracy | 70%+ | Claude predicts avoidance correctly |
| Second brain feel | Qualitative | You trust it with important context |
| Daily indispensable | 100% days | Can't imagine working without it |

---

## What We Are NOT Building

To maintain focus, explicitly exclude:

- Web dashboard or GUI
- Mobile app
- Multi-user features
- Team collaboration
- Public/shareable content
- Database backend (files only)
- Production infrastructure
- Scalability concerns
- Monetization features

These may come later, but are out of scope for personal optimization phase.

---

## Key Decisions Made

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Interface | Terminal-only | Simplicity, speed, integration with dev workflow |
| Primary persona | Youmigo Developer | Most frequent use case |
| Priority | Accountability is core | Creates lasting change; automation amplifies it |
| File structure | Unified CLAUDE.md + modes | Less complexity than multi-file persona |
| Integrations | GitHub, filesystem, curl | Available terminal tools |
| Accountability style | Mirror + Pattern + Challenge | Honest but not punishing |

---

## Open Items for Future Decisions

| Item | Options | Decide By |
|------|---------|-----------|
| Persona files | Unified vs. separate | After v1 testing |
| MCP integration | Now vs. later | After basic automation works |
| Metrics storage | Markdown vs. SQLite | After understanding volume |
| Subagent depth | Minimal vs. full | Based on value seen in v1 |

---

*End of Goals & North Star v1.0*
