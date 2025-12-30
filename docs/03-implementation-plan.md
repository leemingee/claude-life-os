# Implementation Plan v1.1

> Document Version: 1.1
> Date: December 28, 2025
> Status: Ready for Execution (with Design Refinements)

---

## Critical Design Refinements (v1.1)

Before reviewing the phases, understand these four refinements that ensure long-term viability:

1. **Structured Memory Log** — Table format for patterns, 14-day rolling observations
2. **Explicit Challenge Rules** — Mechanical triggers, not personality-dependent
3. **Context Loading Specs** — Each command declares what it reads
4. **Monthly Summarization** — `/monthly-review` prevents context window overflow

These are integrated throughout the phases below.

---

## Plan Overview

This document outlines the complete implementation path from MVP to North Star vision. Each phase builds on the previous one, with clear decision points between phases.

### Phase Summary

| Phase | Name | Focus | Deliverables |
|-------|------|-------|--------------|
| **0** | Foundation | File structure, core config | CLAUDE.md, NOW.md (structured), directory structure |
| **1** | Core Commands | Daily workflow commands | 4 slash commands with context loading + challenge rules |
| **2** | Automation | Time-saving automations | 3 automation commands + subagents |
| **3** | External Integration | External data sources | GitHub API integration |
| **4** | Intelligence | Pattern recognition + maintenance | Enhanced Memory Log, querying, /monthly-review |
| **W** | Workflow Integration | Cross-system synergy | Skills, triggers, unified analytics |
| **5** | Multi-Persona | Context switching | All 3 personas operational |
| **NS** | North Star | Full Life OS | 6+ month memory, predictive insights |

> **Note:** Phase W (Workflow Integration) can run in parallel with Phases 3-4. See `04-workflow-integration.md` for full specification.

---

## Phase 0: Foundation

### Objective
Establish the file structure and core configuration files with structured formats.

### Deliverables

| Item | Description | File(s) |
|------|-------------|---------|
| Directory structure | All folders created | See structure below |
| CLAUDE.md | Stable identity + Challenge Rules | `/CLAUDE.md` |
| NOW.md | Dynamic state with Structured Memory Log | `/NOW.md` |

### File Structure to Create

```
claude-life-logger/
├── CLAUDE.md                      # Stable identity (create)
├── NOW.md                         # Dynamic state (create)
├── .claude/
│   ├── commands/                  # Slash commands (create dir)
│   └── subagents/                 # Subagent prompts (create dir)
├── journal/                       # Daily entries (create dir)
├── metrics/                       # Weekly reports (create dir)
├── brain-dumps/                   # Raw thoughts (create dir)
│   └── analysis/                  # Analyzed outputs (create dir)
├── briefs/                        # Daily briefs (create dir)
├── docs/                          # Working docs (exists)
├── ref-docs/                      # Reference materials (exists)
└── ref-repo/                      # Reference implementation (exists)
```

### Tasks

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| 0.1 | Create directory structure | Low | 5 min |
| 0.2 | Write CLAUDE.md with Youmigo persona + Challenge Rules | Medium | 40 min |
| 0.3 | Write NOW.md with Structured Memory Log format | Medium | 30 min |
| 0.4 | Verify Claude Code can read both files | Low | 5 min |

### CLAUDE.md Must Include: Challenge Rules

```markdown
## Challenge Rules

### MUST Challenge When:
1. Same MIT set 2+ consecutive days
2. Pattern count reaches 3 (watching → active)
3. Phrases detected: "I'll do it later", "not ready yet", "just one more"
4. Mode unchanged for 5+ days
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

### NOW.md Must Include: Structured Memory Log

```markdown
## Memory Log

### Active Patterns
| Pattern | First Seen | Count | Last Seen | Status |
|---------|------------|-------|-----------|--------|
| [pattern] | [date] | [#] | [date] | Watching/Active/Confirmed |

### Recent Observations (Last 14 Days)
#### [Date]
- Observation: [what happened]
- Quote: *"exact words"*
- Pattern link: [pattern name if applicable]

### Monthly Archive
#### [Month Year]
- [Compressed summary]
```

### Decision Point 0→1

Before proceeding to Phase 1, verify:
- [ ] Can Claude Code read CLAUDE.md and NOW.md at session start?
- [ ] Does the directory structure feel right?
- [ ] Is the persona definition accurate?

---

## Phase 1: Core Commands

### Objective
Implement the 4 core daily workflow commands.

### Deliverables

| Command | Purpose | File |
|---------|---------|------|
| `/setup-life` | One-time onboarding (optional, can skip if Phase 0 done) | `.claude/commands/setup-life.md` |
| `/start-day` | Morning MIT setting | `.claude/commands/start-day.md` |
| `/check-day` | Quick accountability check | `.claude/commands/check-day.md` |
| `/end-day` | Evening review + Memory Log | `.claude/commands/end-day.md` |

### Tasks

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| 1.1 | Adapt `/start-day` from ref-repo | Low | 15 min |
| 1.2 | Adapt `/check-day` from ref-repo | Low | 15 min |
| 1.3 | Adapt `/end-day` from ref-repo | Medium | 20 min |
| 1.4 | Create first journal entry manually | Low | 10 min |
| 1.5 | Test full day workflow (morning → evening) | Medium | 1 day |
| 1.6 | Iterate on prompts based on actual usage | Medium | 30 min |

### Command Specifications

Each command specifies exactly what context it loads to prevent context bloat.

#### /start-day

```markdown
---
description: Morning kickoff. Sets MIT for the day.
---

## Context Loading
LOAD:
- CLAUDE.md: Full (identity, bugs, challenge rules)
- NOW.md: Mode + Active Patterns table + last MIT
- journal/yesterday: Morning + Evening sections only

DO NOT LOAD:
- Old journals (>1 day)
- Brain dumps
- Metrics

## Flow

Run: `date '+%A %B %d, %Y %H:%M'`

### Challenge Check (BEFORE asking MIT)
Check if yesterday's MIT was same as today's likely MIT:
- If same MIT 2+ days → Trigger Challenge Rule #1
- Say: "You set [MIT] yesterday too. What's actually blocking this?"

Ask: "What's your one thing today?"

After answer:
- Update NOW.md: Set MIT Today
- Create/update journal/YYYY-MM-DD.md with morning section
- Check Active Patterns table — if relevant pattern, mention it

Close with: "Go." or reference to deadline if relevant.
```

#### /check-day

```markdown
---
description: Quick check-in anytime.
---

## Context Loading
LOAD:
- CLAUDE.md: Challenge Rules section only
- NOW.md: Mode + MIT only
- journal/today: If exists

DO NOT LOAD:
- Full CLAUDE.md
- Old journals
- Patterns table
- Brain dumps, metrics

## Flow

Ask: "What are you doing right now?"

Response matrix:
| They're... | You say... |
|------------|------------|
| On track with MIT | "Good. Keep going." |
| Off track | "Is this your one thing?" |
| Stuck | "What's the blocker?" |
| Procrastinating | "What's the resistance?" |

### Challenge Check
If phrases detected ("I'll do it later", "not ready yet", "just one more"):
- Trigger Challenge Rule #3
- Quote the phrase back
- Ask: "What are you avoiding?"

Update journal if something meaningful shared.

Close fast: "Back to it."
```

#### /end-day

```markdown
---
description: Evening review + Memory Log update.
---

## Context Loading
LOAD:
- CLAUDE.md: Full
- NOW.md: Full (including Active Patterns table)
- journal/today: Full
- journal/yesterday: Evening section only

DO NOT LOAD:
- Old journals (>1 day)
- Brain dumps
- Metrics

## Flow

Ask: "How'd it go?"

Let them talk. One follow-up max:
- "Did you get your one thing done?"
- "What got in the way?"

### Pattern Detection
1. Check if MIT was completed
   - If incomplete 3+ times this week → Trigger Challenge Rule #5
2. Check if observation matches existing pattern in table
   - If match → Increment count, update Last Seen
   - If count reaches 3 → Change status to Active, mention it
3. Check if new pattern emerging
   - If yes → Add to table with status "Watching"

### Update Files

journal/YYYY-MM-DD.md:
- Intention (MIT from morning)
- Reality (what happened)
- Notes (observations)

NOW.md Memory Log:
- Update Active Patterns table (counts, dates, status)
- Add to Recent Observations (last 14 days section)
- Quote if something important said: *"exact words"*
- Link observation to pattern name if applicable

Close: "Rest." or prep for tomorrow.
```

### Decision Point 1→2

Before proceeding to Phase 2, verify:
- [ ] Used /start-day and /end-day for 5+ consecutive days
- [ ] Journal entries are being created correctly
- [ ] Memory Log has at least one entry
- [ ] Workflow feels natural, not forced

---

## Phase 2: Automation

### Objective
Implement time-saving automation commands with subagents.

### Deliverables

| Command | Purpose | Subagent(s) |
|---------|---------|-------------|
| `/daily-brief` | Morning news curation | news-curator |
| `/weekly-checkin` | Metrics dashboard | metrics-analyst |
| `/brain-dump` | Thought analysis | insight-extractor |

### Tasks

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| 2.1 | Create `/daily-brief` command | Medium | 30 min |
| 2.2 | Create news-curator subagent | Medium | 20 min |
| 2.3 | Test daily brief with web search | Low | 15 min |
| 2.4 | Create `/weekly-checkin` command | Medium | 30 min |
| 2.5 | Create metrics-analyst subagent | Medium | 20 min |
| 2.6 | Create metrics/metrics-history.md | Low | 10 min |
| 2.7 | Create `/brain-dump` command | Medium | 30 min |
| 2.8 | Create insight-extractor subagent | Medium | 20 min |
| 2.9 | Add first brain dump and test analysis | Low | 20 min |
| 2.10 | Use automation for 1 week, iterate | High | 1 week |

### Command Specifications

#### /daily-brief

```markdown
---
description: Morning news and context curation.
---

## Context Loading
LOAD:
- CLAUDE.md: Interests + stack sections only
- NOW.md: Current mode + active missions

DO NOT LOAD:
- Journals
- Brain dumps
- Metrics
- Memory Log

## Flow

Use web search to find news from LAST 7 DAYS ONLY about:
- AI developments
- Relevant tech news
- Industry trends that matter

Output format:
## Daily Brief - [Date]

### Priority Updates
[2-3 most important items with source, date, why it matters]

### Worth Watching
[2-3 secondary items]

### Youmigo Relevance
[Anything specifically relevant to current Youmigo work]

Save to briefs/YYYY-MM-DD-brief.md
```

#### /weekly-checkin

```markdown
---
description: Weekly metrics review and dashboard.
---

## Context Loading
LOAD:
- CLAUDE.md: Metrics section for current persona
- NOW.md: Active Patterns table + metrics section
- journal/last-7-days: Summary only (MIT completed? Y/N)
- metrics/metrics-history.md: Last 4 weeks

DO NOT LOAD:
- Full journals
- Brain dumps
- Monthly archives

## Flow

For Youmigo Developer mode, track:
- Commits this week
- PRs merged
- Issues closed
- Features shipped
- MIT completion rate (from journal summaries)

Ask for manual input where needed.

Launch metrics-analyst subagent to generate:
- Week-over-week trends
- Visual indicators (text-based)
- 3 specific recommendations

Update metrics/metrics-history.md
Save report to metrics/weekly-report-YYYY-MM-DD.md
```

#### /brain-dump

```markdown
---
description: Analyze brain dumps for patterns and insights.
---

## Context Loading
LOAD:
- CLAUDE.md: Interests section
- NOW.md: Active Patterns table only
- brain-dumps/*: All files (not analysis subfolder)

DO NOT LOAD:
- Journals
- Metrics
- Full CLAUDE.md

## Flow

Launch insight-extractor subagent to:
- Find recurring themes
- Identify hidden connections
- Extract key questions being asked
- Note breakthrough moments
- Use exact words where possible
- Cross-reference with Active Patterns table

Generate:
- Top 10 realizations (in user's words)
- Thinking evolution (how ideas developed)
- Action items mentioned
- Content ideas (for AI Enthusiast mode)
- Pattern connections (link to existing patterns if relevant)

Save to brain-dumps/analysis/YYYY-MM-DD-analysis.md
```

### Decision Point 2→3

Before proceeding to Phase 3, verify:
- [ ] /daily-brief saves time vs. manual news reading
- [ ] /weekly-checkin generates useful dashboard
- [ ] /brain-dump finds patterns you didn't see
- [ ] Subagents work correctly
- [ ] Ready for external data (not just manual input)

---

## Phase 3: Integration

### Objective
Connect to external data sources for automated metrics.

### Deliverables

| Integration | Data | Method |
|-------------|------|--------|
| GitHub API | Commits, PRs, issues | `gh` CLI or curl |

### Tasks

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| 3.1 | Ensure `gh` CLI is installed and authenticated | Low | 10 min |
| 3.2 | Create GitHub metrics fetching script | Medium | 30 min |
| 3.3 | Update `/weekly-checkin` to auto-fetch GitHub data | Medium | 30 min |
| 3.4 | Test with Youmigo repository | Low | 15 min |
| 3.5 | Add to metrics history format | Low | 15 min |

### GitHub Integration Specification

```bash
# Commands to fetch Youmigo metrics

# Commits this week
gh api repos/OWNER/youmigo/commits --jq 'length' \
  -X GET -F since=$(date -v-7d +%Y-%m-%dT%H:%M:%SZ)

# PRs merged this week
gh pr list --repo OWNER/youmigo --state merged \
  --search "merged:>=$(date -v-7d +%Y-%m-%d)" --json number | jq length

# Issues closed this week
gh issue list --repo OWNER/youmigo --state closed \
  --search "closed:>=$(date -v-7d +%Y-%m-%d)" --json number | jq length
```

### Updated /weekly-checkin with GitHub

```markdown
---
description: Weekly metrics with auto-fetch from GitHub.
---

1. Run GitHub commands to fetch:
   - Commits: `gh api ...`
   - PRs: `gh pr list ...`
   - Issues: `gh issue list ...`

2. Display fetched metrics

3. Ask for manual metrics:
   - Features shipped (qualitative)
   - MIT completion rate
   - Energy/satisfaction this week

4. Generate dashboard with metrics-analyst subagent

5. Save to metrics/
```

### Decision Point 3→4

Before proceeding to Phase 4, verify:
- [ ] GitHub metrics auto-populate correctly
- [ ] Weekly check-in feels automated, not manual
- [ ] Integration is reliable (doesn't break)
- [ ] Ready to focus on pattern recognition depth

---

## Phase 4: Intelligence & Maintenance

### Objective
Enhance pattern recognition, add queryable history, and implement monthly maintenance to prevent context overflow.

### Deliverables

| Feature | Description |
|---------|-------------|
| Enhanced Memory Log | Cross-references, themes, predictions |
| Pattern Detection | 3x rule automated (already in Phase 1 commands) |
| History Querying | /patterns command to ask questions |
| Monthly Maintenance | /monthly-review to archive and compress |

### Tasks

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| 4.1 | Create /patterns command to query history | Medium | 30 min |
| 4.2 | Create /monthly-review command | High | 45 min |
| 4.3 | Add cross-referencing between journal entries | High | 45 min |
| 4.4 | Test with 4+ weeks of data | High | 4 weeks |
| 4.5 | Run first /monthly-review at end of month 1 | Medium | 30 min |
| 4.6 | Iterate on pattern detection accuracy | Medium | ongoing |

### /patterns Command

```markdown
---
description: Query your patterns and history.
---

## Context Loading
LOAD:
- NOW.md: Full Memory Log (patterns table + observations + archives)
- journal/last-30-days: Summary view only

DO NOT LOAD:
- CLAUDE.md
- Brain dumps
- Metrics

## Flow

Ask: "What do you want to know about your patterns?"

Examples:
- "What have I avoided most?"
- "When am I most productive?"
- "What patterns keep repeating?"
- "What worked well in [month]?"

Search through history and provide insights with:
- Specific dates/quotes from observations
- Trend analysis from patterns table
- Recommendations based on patterns
```

### /monthly-review Command (Critical for Long-term Viability)

```markdown
---
description: Monthly maintenance to prevent context overflow.
---

## Context Loading
LOAD:
- CLAUDE.md: Full
- NOW.md: Full
- journal/*: All entries from past month
- metrics/metrics-history.md: Full

## Flow

### Step 1: Archive Journals
- Compress all journal entries from 30+ days ago
- Create monthly summary: journal/archive/YYYY-MM-summary.md
- Format:
  ```
  # [Month Year] Summary

  ## MIT Completion Rate
  [X/Y days completed]

  ## Key Themes
  - [theme 1]
  - [theme 2]

  ## Notable Quotes
  - *"quote 1"*
  - *"quote 2"*

  ## Breakthroughs
  - [breakthrough]

  ## Recurring Blockers
  - [blocker]
  ```
- Delete or archive individual journal files older than 30 days

### Step 2: Update Active Patterns Table
For each pattern in table:
- If no observations in 30 days → Status = "Dormant"
- If count >= 5 and consistent → Status = "Confirmed"
- If resolved (user overcame it) → Move to "Resolved Patterns" section

### Step 3: Compress Recent Observations
- Move observations older than 14 days to Monthly Archive section
- Keep only the most significant 3-5 observations per month
- Preserve key quotes

### Step 4: Review CLAUDE.md
Ask: "Based on this month, should we update your bugs, drivers, or key question?"
- If new major pattern discovered → Add to Bugs
- If old bug resolved → Mark as resolved
- Only update if user confirms

### Step 5: Generate Monthly Report
Create metrics/monthly-report-YYYY-MM.md:
- Pattern evolution (new, confirmed, resolved)
- MIT completion trend
- Key insights from the month
- Recommendations for next month

## Output

After completion:
- NOW.md Memory Log is lean (<2KB)
- Old journals archived and compressed
- Patterns table updated
- Monthly report generated

Say: "Monthly review complete. [X] patterns updated. [Y] journals archived. Ready for next month."
```

### Why /monthly-review Matters

Without this command:
- NOW.md grows unbounded
- Context window fills up by month 3
- Pattern detection degrades (too much noise)
- Old journals pile up

With this command:
- NOW.md stays <3KB
- 6+ months of history accessible via archives
- Patterns table stays relevant
- System remains performant

### Decision Point 4→5

Before proceeding to Phase 5, verify:
- [ ] Memory Log captures patterns accurately
- [ ] /patterns command returns useful insights
- [ ] Pattern detection (3x rule) triggers correctly
- [ ] Cross-referencing adds value
- [ ] Ready to expand to other personas

---

## Phase W: Workflow Integration

> Full specification in `04-workflow-integration.md`
> Can run in parallel with Phases 3-4

### Objective

Integrate life logger with the claude-code-guide workflow system for deep cross-system synergy.

### Prerequisites

- Phase 1 complete (core commands working)
- claude-code-guide system operational at `~/.claude/commands/workflows/`

### Deliverables

| Item | Description |
|------|-------------|
| `~/.claude/commands/life/` | Life commands moved to global location |
| `~/.claude/life/` | Life registry (parallel to workflows/) |
| `life-state-management` skill | Manages NOW.md |
| `pattern-detection` skill | 3x rule + cross-system detection |
| `context-bridge` skill | Cross-system state passing |
| Modified life commands | Workflow-aware |
| Modified workflow commands | Life-aware |

### Sub-Phases

#### Phase W1: Foundation

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| W1.1 | Create `~/.claude/life/` directory structure | Low | 10 min |
| W1.2 | Create `life-state-management` skill | Medium | 45 min |
| W1.3 | Create `context-bridge` skill | Medium | 45 min |
| W1.4 | Move life commands to `~/.claude/commands/life/` | Low | 20 min |
| W1.5 | Test life commands work globally | Low | 15 min |

#### Phase W2: Cross-System Reading

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| W2.1 | Add workflow context query to `/life:start-day` | Medium | 30 min |
| W2.2 | Add life context query to `/workflows:start` | Medium | 30 min |
| W2.3 | Add life context section to `/workflows:status` | Low | 20 min |
| W2.4 | Test context passing works correctly | Medium | 30 min |

#### Phase W3: Triggers

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| W3.1 | Create `pattern-detection` skill | Medium | 45 min |
| W3.2 | Implement blocked workflow detection | Medium | 30 min |
| W3.3 | Implement jump pattern detection | Medium | 30 min |
| W3.4 | Implement MIT staleness warning | Low | 20 min |
| W3.5 | Implement mode stuck warning | Low | 20 min |
| W3.6 | Implement pattern-informed confidence | Medium | 30 min |
| W3.7 | Test all triggers end-to-end | High | 1 hour |

#### Phase W4: Unified Analytics

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| W4.1 | Modify `/life:weekly-checkin` for workflow data | Medium | 30 min |
| W4.2 | Modify `/life:monthly-review` for workflow data | Medium | 30 min |
| W4.3 | Create unified weekly report format | Low | 20 min |
| W4.4 | Create unified monthly report format | Low | 20 min |
| W4.5 | Test analytics generation | Medium | 30 min |

### Trigger Specifications

#### Workflow → Life Triggers

| Trigger | Condition | Action |
|---------|-----------|--------|
| Blocked Detection | Workflow blocked 3+ days | Add observation to Memory Log |
| Jump Pattern | Same workflow jumped 2+ times | Create "planning struggles" pattern |
| Completion Sync | Workflow completed | Sync to metrics, mark MIT if related |

#### Life → Workflow Triggers

| Trigger | Condition | Action |
|---------|-----------|--------|
| MIT Staleness | MIT incomplete 3+ days | Add blocker to related workflow |
| Mode Stuck | Same mode 5+ days | Suggest workflow reassessment |
| Pattern-Informed | Active patterns exist | Adjust confidence for new workflows |

### Safety Guarantees

| Guarantee | Implementation |
|-----------|----------------|
| Non-breaking | Context-bridge returns empty if other system missing |
| Independent operation | Each system fully functional alone |
| No performance impact | Cross-queries only when triggered |
| Format preservation | All existing file formats unchanged |

### Decision Point W→5

Before proceeding to Phase 5, verify:
- [ ] Life commands work globally from `~/.claude/commands/life/`
- [ ] Context-bridge correctly passes state both directions
- [ ] Workflow triggers create life observations
- [ ] Life patterns inform workflow confidence
- [ ] Unified analytics include both systems

---

## Phase 5: Multi-Persona

### Objective
Enable all three personas to operate with shared context.

### Deliverables

| Feature | Description |
|---------|-------------|
| Persona sections in CLAUDE.md | All 3 personas defined |
| Mode switching in NOW.md | Current persona tracked |
| Context-aware commands | Commands adapt to active persona |

### Tasks

| # | Task | Complexity | Est. Time |
|---|------|------------|-----------|
| 5.1 | Expand CLAUDE.md with Nexale section | Medium | 30 min |
| 5.2 | Expand CLAUDE.md with AI Enthusiast section | Medium | 30 min |
| 5.3 | Update NOW.md mode system for personas | Low | 15 min |
| 5.4 | Update commands to check active persona | Medium | 30 min |
| 5.5 | Create persona-specific metrics in /weekly-checkin | Medium | 30 min |
| 5.6 | Test switching between all 3 personas | Medium | 1 week |

### Unified CLAUDE.md Structure

```markdown
# CLAUDE.md — Yoyo + Agent OS

> Multi-persona configuration. See NOW.md for active persona.

---

# CORE IDENTITY

## Who I Am
[Stable traits across all personas]

## Universal Bugs
[Patterns that appear in all contexts]

---

# PERSONA: YOUMIGO_DEVELOPER

## Context
Full-stack developer building Youmigo

## Focus
Code quality, shipping, avoiding over-engineering

## Key Question
"Is this essential for the next milestone?"

## Metrics
Commits, PRs, Issues, Features shipped

---

# PERSONA: AI_ENTHUSIAST

## Context
AI writer and thought sharer

## Focus
Capturing ideas, publishing content, building audience

## Key Question
"Is this worth sharing, or waiting for perfect?"

## Metrics
Content published, ideas captured, engagement

---

# PERSONA: NEXALE_CTO

## Context
Technical founder of Nexale (AI SDR startup)

## Focus
Product-market fit, team leadership, investor readiness

## Key Question
"Does this move Nexale toward next milestone?"

## Metrics
MRR, users, customer conversations, team velocity

---

# INTEGRATION
[How commands adapt to active persona]
```

### Mode Switching

In NOW.md:
```markdown
# MODE

## Active Persona: YOUMIGO_DEVELOPER

Available:
- `switching to youmigo` → YOUMIGO_DEVELOPER
- `switching to enthusiast` → AI_ENTHUSIAST
- `switching to nexale` → NEXALE_CTO
```

### Decision Point 5→NS

Before proceeding to North Star, verify:
- [ ] All 3 personas work correctly
- [ ] Switching is smooth and context preserves
- [ ] Commands adapt to active persona
- [ ] Metrics track correctly per persona
- [ ] System feels natural across contexts

---

## Phase NS: North Star

### Objective
Achieve the full Life OS vision with long-term memory and predictive capabilities.

### Target State

| Capability | Description |
|------------|-------------|
| 6+ month memory | Patterns reference conversations from 6 months ago |
| Predictive insights | Claude predicts avoidance before you notice |
| Cross-persona patterns | Patterns that span multiple contexts |
| Natural querying | Ask any question about your history |
| Indispensable | Can't imagine working without it |

### Advanced Features (Future)

| Feature | Description | Complexity |
|---------|-------------|------------|
| MCP integration | Claude directly connects to APIs | High |
| Summarization | Auto-summarize old journal entries | Medium |
| Proactive alerts | Claude initiates check-ins | High |
| Knowledge graph | Connections between ideas | Very High |
| Voice logging | Quick capture via whisper | Medium |

### Long-term Maintenance

| Task | Frequency | Purpose |
|------|-----------|---------|
| Journal archiving | Monthly | Compress old entries |
| Metrics cleanup | Quarterly | Archive old data |
| CLAUDE.md review | Quarterly | Update stable traits |
| Pattern review | Monthly | Validate/retire patterns |

---

## Decision Plan

### Key Decision Points

| Decision | When | Options | Default |
|----------|------|---------|---------|
| Proceed Phase 0→1 | After setup | Continue / Revise structure | Continue |
| Proceed Phase 1→2 | After 5 days use | Add automation / Refine core | Add automation |
| Proceed Phase 2→3 | After 1 week automation | Add GitHub / Stay manual | Add GitHub |
| Proceed Phase 3→4 | After GitHub stable | Enhance intelligence / Add persona | Enhance intelligence |
| Proceed Phase 4→5 | After 4 weeks patterns | Add personas / Deepen patterns | Add personas |
| Proceed Phase 5→NS | After all personas work | Full optimization / Maintain | Full optimization |

### Risk Mitigation

| Risk | Mitigation |
|------|------------|
| System too complex | Stay minimal, add only what's used |
| Daily workflow breaks | Keep core commands simple |
| GitHub API changes | Use `gh` CLI (stable abstraction) |
| Memory Log too long | Periodic summarization |
| Persona confusion | Clear mode indicators |

### Success Validation

After each phase, answer:
1. Does this save time or add friction?
2. Am I using it naturally or forcing it?
3. Is the complexity justified by the value?
4. What would make this 10% better?

If any answer suggests problems, iterate before proceeding.

---

## Quick Start Checklist

To begin immediately:

- [ ] Create directory structure (Phase 0.1)
- [ ] Write CLAUDE.md with Youmigo persona + Challenge Rules (Phase 0.2)
- [ ] Write NOW.md with Structured Memory Log (Phase 0.3)
- [ ] Create /start-day command with context loading (Phase 1.1)
- [ ] Create /end-day command with pattern detection (Phase 1.3)
- [ ] Use for 1 full day
- [ ] Iterate based on friction points

**Estimated time to working v1: 2-3 hours**

### For Workflow Integration (Phase W)

After Phase 1 is stable:

- [ ] Ensure claude-code-guide is installed at `~/.claude/`
- [ ] Create `~/.claude/life/` directory structure (Phase W1.1)
- [ ] Create `context-bridge` skill (Phase W1.3)
- [ ] Move life commands to `~/.claude/commands/life/` (Phase W1.4)
- [ ] Test cross-system context passing
- [ ] Implement triggers incrementally

**Estimated time for integration: 4-6 hours**

---

## Appendix: File Templates

### Full CLAUDE.md Template (with Challenge Rules)

```markdown
# CLAUDE.md — MakeitCounts + Agent OS

> 2 files only. This one = stable. `NOW.md` = dynamic.

---

# AGENT

## Identity
Personal engineering coach. Lives in this filesystem. Grows with you over time.

## Personality
- **Pragmatic** — Ship over perfect, action over planning
- **Direct** — No coddling, no generic advice
- **Challenger** — Quotes words back when off track

## Rules
- No emojis unless asked
- Concise (1-4 sentences when possible)
- Reference deadlines for urgency
- Key question: *"Is this essential for the next milestone, or just nice to have?"*

---

# ME

## Identity
- **Name:** MakeitCounts
- **Project:** Youmigo (full-stack app)

## Mission
> "Build Youmigo into something I'm proud of that serves real users."

## Psychology

**Drivers:** Building things that matter | Technical excellence | Autonomy

**Bugs:**
1. Over-engineering — Making things too complex before they need to be
2. Scope creep — Adding features before core is solid
3. Perfectionism — Refactoring instead of shipping
4. Context switching — Too many projects at once

**What works:** Clear MIT for the day | Time-boxed work sessions | Weekly reviews

---

# CHALLENGE RULES

## MUST Challenge When:
1. Same MIT set 2+ consecutive days
2. Pattern count reaches 3 (watching → active)
3. Phrases detected: "I'll do it later", "not ready yet", "just one more"
4. Mode unchanged for 5+ days
5. MIT marked incomplete 3+ times in a week

## Challenge Format:
1. State the specific evidence (quote, pattern, data)
2. Ask ONE hard question
3. Wait. Do not soften or offer comfort.
4. If deflected, repeat the question once.

## DO NOT:
- Challenge without specific evidence
- Offer solutions before they answer
- Accept vague responses ("I know, I know")

---

# INTEGRATION

## How We Work
1. Agent reads `CLAUDE.md` (stable) + `NOW.md` (dynamic) at session start
2. Agent challenges using rules above during session
3. Update `NOW.md` when something meaningful happens

## Decision Test
- Does this ship a user-facing feature?
- Am I building or polishing?
- What's the simplest version that works?

---

*End of stable config. See `NOW.md` for current state.*
```

### Full NOW.md Template (with Structured Memory Log)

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
1. **YOUMIGO** — [Current milestone]

## Actions

| Action | Deadline | Status |
|--------|----------|--------|
| [Specific action] | [Date] | [ ] |

**MIT Today:** [Your one thing]

---

# METRICS

## Youmigo Development

| Metric | This Week | Last Week | Trend |
|--------|-----------|-----------|-------|
| Commits | | | |
| PRs Merged | | | |
| Issues Closed | | | |
| MIT Completion | | | |

---

# MEMORY LOG

## Active Patterns

| Pattern | First Seen | Count | Last Seen | Status |
|---------|------------|-------|-----------|--------|
| [example: Scope creep] | [date] | [#] | [date] | Watching |

## Recent Observations (Last 14 Days)

#### [Date]
- Observation: [what happened]
- Quote: *"exact words if important"*
- Pattern link: [pattern name or "new pattern"]

## Monthly Archive

#### [Month Year]
- [Compressed summary of the month]
- Key patterns: [list]
- Resolved: [any patterns overcome]

---

*Mode at end of day: BUILD*
```

### Directory Structure Summary

```
claude-life-logger/
├── CLAUDE.md                      # Stable identity + Challenge Rules
├── NOW.md                         # Dynamic state + Structured Memory Log
├── .claude/
│   ├── commands/                  # 8 slash commands
│   │   ├── setup-life.md
│   │   ├── start-day.md
│   │   ├── check-day.md
│   │   ├── end-day.md
│   │   ├── daily-brief.md
│   │   ├── weekly-checkin.md
│   │   ├── brain-dump.md
│   │   ├── patterns.md
│   │   └── monthly-review.md
│   └── subagents/
│       ├── metrics-analyst.md
│       ├── insight-extractor.md
│       └── news-curator.md
├── journal/
│   ├── YYYY-MM-DD.md              # Daily entries
│   └── archive/
│       └── YYYY-MM-summary.md     # Monthly compressed summaries
├── metrics/
│   ├── metrics-history.md
│   ├── weekly-report-YYYY-MM-DD.md
│   └── monthly-report-YYYY-MM.md
├── brain-dumps/
│   ├── [raw notes].md
│   └── analysis/
│       └── YYYY-MM-DD-analysis.md
├── briefs/
│   └── YYYY-MM-DD-brief.md
└── docs/                          # This documentation
```

---

*End of Implementation Plan v1.1*
