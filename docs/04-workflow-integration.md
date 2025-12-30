# Workflow Integration Specification v1.0

> Document Version: 1.0
> Date: December 28, 2025
> Status: Design Complete
> Integration Target: claude-code-guide workflow system

---

## Executive Summary

This document specifies the deep integration between **Claude Life Logger** and the **Claude Code Guide workflow system**. The integration is designed to be:

- **Additive** — Each system works independently; integration enhances both
- **Non-breaking** — No changes to existing workflow command behavior
- **Context-preserving** — State flows bidirectionally between systems
- **Performance-neutral** — No additional overhead unless integration features used

---

## Integration Philosophy

### Core Principle: Mutual Awareness Without Coupling

```
┌─────────────────────────────────────────────────────────────────┐
│                     INTEGRATION LAYER                           │
│  ┌─────────────────────┐     ┌─────────────────────┐           │
│  │   Workflow System   │◄───►│    Life System      │           │
│  │                     │     │                     │           │
│  │  workflow-state.md  │     │  NOW.md Memory Log  │           │
│  │  features/{ID}/     │     │  journal/           │           │
│  │  ~/.claude/workflows│     │  ~/.claude/life/    │           │
│  └─────────────────────┘     └─────────────────────┘           │
│            │                           │                        │
│            └───────────┬───────────────┘                        │
│                        ▼                                        │
│              Shared Context Bridge                              │
│         (cross-system state awareness)                          │
└─────────────────────────────────────────────────────────────────┘
```

Each system:
1. Can read the other's state
2. Can trigger cross-system actions
3. Maintains its own persistence
4. Works fully if the other is absent

---

## Integration Points

### 1. State Cross-Reference

Both systems maintain state that can inform the other:

| Workflow State | Life State | Cross-Reference Value |
|----------------|------------|----------------------|
| Current checkpoint | Current mode | BUILD mode + IMPLEMENTATION checkpoint = aligned |
| Blocked workflows | Active patterns | Recurring blockers may indicate life patterns |
| Jump history | Pattern count | Frequent jumps may indicate planning bug |
| Completion rate | MIT completion | Correlation between task and life success |

### 2. Trigger Points

Events in one system can trigger actions in the other:

| Trigger Event | Source | Target Action |
|---------------|--------|---------------|
| Workflow blocked 3+ days | Workflow | Add observation to Life Memory Log |
| Same workflow jumped 2+ times | Workflow | Create life pattern "planning struggles" |
| MIT incomplete 3+ days | Life | Flag related workflows for review |
| Mode stuck 5+ days | Life | Suggest workflow reassessment |
| Pattern reaches "Active" status | Life | Annotate related workflow docs |

### 3. Context Passing

When invoking cross-system commands, relevant context is passed:

```markdown
## Context Bridge Format

When life command invoked from workflow context:
- Pass: Current workflow ID, checkpoint, blockers
- Use: Inform pattern detection, connect observations to tasks

When workflow command invoked from life context:
- Pass: Current mode, MIT, active patterns
- Use: Inform confidence assessment, flag potential issues
```

---

## Shared Architecture

### Two-Tier Storage (Unified)

```
~/.claude/                              # GLOBAL (shared across all repos)
├── commands/
│   ├── workflows/                      # Existing workflow commands
│   │   ├── start.md
│   │   ├── implement.md
│   │   ├── status.md
│   │   ├── jump.md
│   │   └── ...
│   │
│   └── life/                           # NEW: Life commands (global)
│       ├── start-day.md
│       ├── check-day.md
│       ├── end-day.md
│       ├── daily-brief.md
│       ├── weekly-checkin.md
│       ├── patterns.md
│       └── monthly-review.md
│
├── skills/
│   ├── workflow-state-management/      # Existing
│   ├── workflow-registry/              # Existing
│   ├── life-state-management/          # NEW: Manages NOW.md
│   ├── pattern-detection/              # NEW: 3x rule, triggers
│   └── context-bridge/                 # NEW: Cross-system state
│
├── workflows/                          # Existing workflow registry
│   ├── registry.json
│   ├── projects/
│   └── analytics/
│
└── life/                               # NEW: Life registry
    ├── registry.json                   # Active goals, habits
    ├── domains/                        # Per-domain tracking
    │   ├── development.json            # Youmigo, etc.
    │   ├── startup.json                # Nexale
    │   └── personal.json               # Health, learning
    └── analytics/
        ├── weekly/
        └── monthly/

{repo}/                                 # LOCAL (per-repository)
├── .claude/
│   ├── CLAUDE.md                       # MERGED: workflow + life context
│   └── agents/                         # Domain reviewers (existing)
│
├── features/                           # Workflow task directories
│   └── {ISSUE-ID}/
│       └── workflow-state.md
│
├── CLAUDE.md                           # Life stable identity
├── NOW.md                              # Life dynamic state
├── journal/                            # Life journals
├── metrics/                            # Life metrics
└── brain-dumps/                        # Life thoughts
```

### Merged CLAUDE.md Structure

The repo-level CLAUDE.md combines both systems:

```markdown
# CLAUDE.md — MakeitCounts + Agent OS

> Unified workflow and life system. See NOW.md for life state.
> See features/{ID}/workflow-state.md for task state.

---

# AGENT

## Identity
Personal engineering coach and accountability partner.
Manages both development workflows and life patterns.

## Personality
- **Pragmatic** — Ship over perfect
- **Direct** — No coddling
- **Challenger** — Quotes words back, follows challenge rules

## Rules
- No emojis unless asked
- Concise (1-4 sentences)
- Reference deadlines and patterns
- Cross-reference workflow blockers with life patterns

---

# ME

[Standard life logger identity section]

---

# CHALLENGE RULES

[Standard life logger challenge rules]

---

# WORKFLOW SYSTEM

## Commands
| Command | Purpose |
|---------|---------|
| `/workflows:start` | Start development task |
| `/workflows:implement` | Continue task |
| `/workflows:status` | Check task state |
| `/workflows:jump` | Backtrack phases |

## Checkpoints
REQUIREMENTS → PLAN → IMPLEMENTATION → REVIEW → COMPLETE

## Integration with Life System
- Blocked workflows (3+ days) trigger life observation
- Frequent jumps logged as potential planning pattern
- Task completion informs weekly metrics

---

# LIFE SYSTEM

## Commands
| Command | Purpose |
|---------|---------|
| `/life:start-day` | Morning MIT |
| `/life:check-day` | Quick accountability |
| `/life:end-day` | Evening review |
| `/life:patterns` | Query patterns |

## Integration with Workflow System
- MIT can reference active workflow tasks
- Mode stuck 5+ days suggests workflow reassessment
- Patterns inform workflow confidence assessment

---

# INTEGRATION TRIGGERS

## Workflow → Life
| Condition | Action |
|-----------|--------|
| Workflow blocked 3+ days | Add to Memory Log: "Blocked on {ID}: {reason}" |
| Same workflow jumped 2+ times | Create pattern: "Planning struggles on {type}" |
| Workflow completed | Note in journal if was MIT |

## Life → Workflow
| Condition | Action |
|-----------|--------|
| MIT incomplete 3+ days | Add blocker to related workflow |
| Pattern "context switching" active | Lower confidence for new workflows |
| Mode BUILD but no workflow active | Suggest /workflows:start |

---

*End of merged config.*
```

---

## New Skills Specifications

### Skill: life-state-management

```markdown
# Life State Management Skill

## Purpose
Manages NOW.md Memory Log with structured operations.
Parallel to workflow-state-management skill.

## Operations

### Initialize
Create NOW.md with:
- Mode section
- This Week section (empty)
- Metrics section (empty)
- Memory Log section (empty patterns table, empty observations)

### Read State
Return current:
- Mode
- MIT
- Active patterns (table)
- Recent observations (last 14 days)

### Update MIT
Set new MIT Today value.
If same as yesterday, increment "repeat count" metadata.

### Add Observation
Add to Recent Observations section:
- Date
- Observation text
- Quote if provided
- Pattern link if applicable

### Update Pattern
Modify Active Patterns table:
- Increment count
- Update Last Seen
- Change status if threshold reached

### Create Pattern
Add new row to Active Patterns table:
- Pattern name
- First Seen = today
- Count = 1
- Status = Watching

### Archive Month
Move observations older than 14 days to Monthly Archive.
Compress to summary format.

## Validation
- NOW.md must exist
- Pattern status must be: Watching | Active | Confirmed | Dormant
- Dates must be valid format
```

### Skill: pattern-detection

```markdown
# Pattern Detection Skill

## Purpose
Analyzes state for pattern triggers.
Implements 3x rule and cross-system detection.

## Operations

### Check MIT Repeat
Input: Current MIT, yesterday's MIT
Output: { repeated: bool, count: int }

If repeated 2+ times, flag for challenge.

### Check Pattern Threshold
Input: Pattern name
Output: { count: int, shouldPromote: bool }

If count >= 3 and status = Watching, recommend promotion to Active.

### Check Mode Stuck
Input: Current mode, mode history
Output: { stuck: bool, days: int }

If same mode 5+ days, flag for challenge.

### Scan Workflow Blockers
Input: Workflow registry
Output: [ { workflowId, blockerAge, reason } ]

Find workflows blocked 3+ days.
For each, check if related to active life pattern.

### Detect Cross-System Patterns
Input: Workflow jump history, Life pattern history
Output: [ { pattern, evidence, recommendation } ]

Correlate workflow struggles with life patterns.
Example: Frequent PLAN jumps + "perfectionism" pattern = "planning paralysis"

## Trigger Actions

When pattern detected:
1. Log to observation
2. If threshold reached, promote pattern
3. If cross-system, annotate both states
```

### Skill: context-bridge

```markdown
# Context Bridge Skill

## Purpose
Passes relevant state between workflow and life systems.
Ensures neither system operates in isolation.

## Operations

### Get Workflow Context
Returns for life system:
- Active workflow IDs
- Current checkpoints
- Blockers (if any)
- Recent completions
- Jump history (last 7 days)

### Get Life Context
Returns for workflow system:
- Current mode
- MIT today
- Active patterns (names only)
- Recent challenges triggered
- Pattern count for common issues

### Enrich Life Observation
Input: Observation text
Output: Observation + workflow context

If observation mentions task/feature, link to workflow ID.
If workflow blocked, add blocker context.

### Enrich Workflow Blocker
Input: Blocker reason
Output: Blocker + life context

If blocker relates to known pattern, link pattern.
If MIT related, add MIT context.

### Sync Completion
When workflow completes:
- If was MIT, mark MIT complete in journal
- Add to weekly metrics
- Note in observation if significant

When MIT completes:
- If related to workflow, note in workflow docs
- Update workflow progress if applicable
```

---

## Integration Triggers (Detailed)

### Workflow → Life Triggers

#### Trigger 1: Blocked Workflow Detection

```markdown
## Condition
Workflow in IMPLEMENTATION checkpoint for 3+ days with no progress.

## Detection
Run daily during /life:start-day or /life:end-day.
Query workflow registry for stale workflows.

## Action
1. Add observation to NOW.md Memory Log:
   ```
   #### [Date]
   - Observation: Workflow {ID} blocked for {N} days. Reason: {blocker}
   - Pattern link: [check if matches existing pattern]
   ```

2. If blocker matches existing pattern, increment count

3. If blocker is new type, create Watching pattern

## User Notification
During /life:end-day:
"Noticed {ID} has been blocked for {N} days. Worth discussing?"
```

#### Trigger 2: Jump Pattern Detection

```markdown
## Condition
Same workflow jumped backward 2+ times total.

## Detection
Check workflow-state.md jump history.

## Action
1. Create or update pattern: "Planning struggles ({workflow type})"
   - First jump: Create as Watching
   - Second jump: Promote to Active, trigger challenge

2. Add observation:
   ```
   #### [Date]
   - Observation: Jumped back on {ID} again. This is jump #{N}.
   - Quote: *"{jump reason from workflow-state}"*
   - Pattern link: Planning struggles
   ```

## Challenge
If pattern becomes Active:
"You've jumped back on this workflow twice now. The reason was '{reason}'.
Is there a deeper issue with how you're approaching {workflow type} tasks?"
```

#### Trigger 3: Completion Sync

```markdown
## Condition
Workflow reaches COMPLETE checkpoint.

## Detection
Workflow status change to COMPLETE.

## Action
1. If workflow was today's MIT:
   - Mark MIT as complete in journal
   - Add positive observation

2. Add to weekly metrics:
   - Increment "Features shipped" or relevant metric

3. If workflow had blockers that were overcome:
   - Note the resolution strategy
   - Check if resolves any active patterns
```

### Life → Workflow Triggers

#### Trigger 4: MIT Staleness Warning

```markdown
## Condition
MIT incomplete for 3+ consecutive days.

## Detection
During /life:start-day, check MIT history.

## Action
1. If MIT relates to a workflow:
   - Add blocker to workflow-state.md:
     "Life pattern: MIT set but incomplete for 3 days"

2. Trigger challenge (from Challenge Rules)

3. Suggest workflow reassessment:
   "This MIT has been set for 3 days. Should we check /workflows:status {ID}?"
```

#### Trigger 5: Mode Stuck Warning

```markdown
## Condition
Same mode for 5+ consecutive days.

## Detection
During /life:end-day, check mode history.

## Action
1. Add observation:
   ```
   #### [Date]
   - Observation: Been in {MODE} mode for {N} days straight.
   - Pattern link: [context switching or lack thereof]
   ```

2. If mode is BUILD but no active workflows:
   "You've been in BUILD mode for {N} days but no active workflows.
   Should we /workflows:start something or switch modes?"

3. If mode is BUILD with stale workflow:
   "You've been in BUILD mode for {N} days. {ID} hasn't progressed.
   Time to /workflows:jump or change approach?"
```

#### Trigger 6: Pattern-Informed Confidence

```markdown
## Condition
Starting new workflow while certain patterns are Active.

## Detection
During /workflows:start, query life context via context-bridge.

## Action
Adjust confidence assessment based on patterns:

| Active Pattern | Confidence Adjustment |
|----------------|----------------------|
| "Scope creep" | Lower by 1 level for feature work |
| "Perfectionism" | Lower by 1 level for any task |
| "Context switching" | Warn about adding new workflow |
| "Planning struggles" | Force Low confidence (full planning) |

Example warning:
"Note: You have an active 'scope creep' pattern.
Starting with Low confidence mode for explicit scope boundaries."
```

---

## Command Modifications

### Modified: /life:start-day

Add to existing command:

```markdown
## Cross-System Checks (run silently)

1. Query workflow registry via context-bridge
2. Check for blocked workflows (3+ days)
3. Check for stale workflows in current project

If issues found, mention after MIT is set:
"Also noticed: {workflow ID} has been blocked for {N} days. Related to today's focus?"
```

### Modified: /life:end-day

Add to existing command:

```markdown
## Cross-System Sync (run after user response)

1. If MIT was workflow-related and completed:
   - Sync completion to workflow-state.md
   - Add to metrics

2. Check for new workflow blockers today:
   - If any, add to observations with workflow context

3. Check mode duration:
   - If 5+ days same mode, trigger stuck warning

4. Run pattern detection:
   - Check workflow jump history
   - Correlate with life patterns
   - Create/update patterns as needed
```

### Modified: /workflows:start

Add to existing command:

```markdown
## Life Context Check (run before confidence assessment)

1. Query life context via context-bridge
2. Check for Active patterns that affect confidence
3. Check current mode (if not BUILD, warn)

Adjust confidence output:
"Confidence: Medium (lowered from High due to active 'perfectionism' pattern)"
```

### Modified: /workflows:status

Add to existing command:

```markdown
## Life Context Section (optional, add to output)

If workflow has been active 3+ days:
---
### Life Context
- Current mode: {mode}
- Related patterns: {any patterns mentioning this workflow type}
- MIT today: {MIT if related}
---
```

---

## Data Flow Diagrams

### Daily Flow

```
Morning:
┌─────────────────┐
│ /life:start-day │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────┐
│ 1. Read NOW.md              │
│ 2. Query workflow registry  │
│ 3. Check blocked workflows  │
│ 4. Set MIT                  │
│ 5. Note workflow issues     │
└─────────────────────────────┘

During Day:
┌─────────────────────────────┐
│ /workflows:implement {ID}   │◄──┐
└────────┬────────────────────┘   │
         │                        │
         ▼                        │
┌─────────────────────────────┐   │
│ 1. Read workflow-state.md   │   │
│ 2. Query life context       │   │
│ 3. Adjust confidence        │   │
│ 4. Execute subtask          │   │
│ 5. If blocked, note reason  │───┘
└─────────────────────────────┘

Evening:
┌─────────────────┐
│ /life:end-day   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────┐
│ 1. Read NOW.md              │
│ 2. Get user reflection      │
│ 3. Sync workflow completions│
│ 4. Run pattern detection    │
│ 5. Update Memory Log        │
│ 6. Check mode duration      │
└─────────────────────────────┘
```

### Weekly Flow

```
┌──────────────────────┐
│ /life:weekly-checkin │
└──────────┬───────────┘
           │
           ▼
┌─────────────────────────────────────┐
│ 1. Query workflow registry          │
│    - Workflows completed this week  │
│    - Workflows blocked              │
│    - Jump frequency                 │
│                                     │
│ 2. Query life registry              │
│    - MIT completion rate            │
│    - Pattern changes                │
│    - Mode distribution              │
│                                     │
│ 3. Cross-correlate                  │
│    - Workflow success vs MIT success│
│    - Blockers vs patterns           │
│                                     │
│ 4. Generate unified report          │
└─────────────────────────────────────┘
```

### Monthly Flow

```
┌──────────────────────┐
│ /life:monthly-review │
└──────────┬───────────┘
           │
           ▼
┌─────────────────────────────────────┐
│ 1. Archive journals                 │
│ 2. Archive workflow analytics       │
│ 3. Cross-system pattern analysis    │
│    - Which patterns affected work?  │
│    - Which workflows revealed bugs? │
│ 4. Update CLAUDE.md if major        │
│    insight discovered               │
│ 5. Generate integrated monthly      │
│    report                           │
└─────────────────────────────────────┘
```

---

## Implementation Phases

### Phase I1: Foundation (Add to Phase 2)

| Task | Description | Est. Time |
|------|-------------|-----------|
| I1.1 | Create `~/.claude/life/` directory structure | 10 min |
| I1.2 | Create `life-state-management` skill | 45 min |
| I1.3 | Create `context-bridge` skill | 45 min |
| I1.4 | Move life commands to `~/.claude/commands/life/` | 20 min |
| I1.5 | Test life commands work globally | 15 min |

### Phase I2: Cross-System Reading (Add to Phase 3)

| Task | Description | Est. Time |
|------|-------------|-----------|
| I2.1 | Add workflow context query to `/life:start-day` | 30 min |
| I2.2 | Add life context query to `/workflows:start` | 30 min |
| I2.3 | Add life context section to `/workflows:status` | 20 min |
| I2.4 | Test context passing works correctly | 30 min |

### Phase I3: Triggers (Add to Phase 4)

| Task | Description | Est. Time |
|------|-------------|-----------|
| I3.1 | Create `pattern-detection` skill | 45 min |
| I3.2 | Implement blocked workflow detection | 30 min |
| I3.3 | Implement jump pattern detection | 30 min |
| I3.4 | Implement MIT staleness warning | 20 min |
| I3.5 | Implement mode stuck warning | 20 min |
| I3.6 | Implement pattern-informed confidence | 30 min |
| I3.7 | Test all triggers end-to-end | 1 hour |

### Phase I4: Unified Analytics (Add to Phase 4)

| Task | Description | Est. Time |
|------|-------------|-----------|
| I4.1 | Modify `/life:weekly-checkin` for workflow data | 30 min |
| I4.2 | Modify `/life:monthly-review` for workflow data | 30 min |
| I4.3 | Create unified weekly report format | 20 min |
| I4.4 | Create unified monthly report format | 20 min |
| I4.5 | Test analytics generation | 30 min |

---

## Safety Guarantees

### Non-Breaking Changes

| Guarantee | How Ensured |
|-----------|-------------|
| Workflow commands work without life system | Context-bridge returns empty if life files missing |
| Life commands work without workflow system | Context-bridge returns empty if workflow registry missing |
| No performance impact if integration unused | Cross-system queries only run when triggered |
| Existing workflow-state.md format unchanged | Life context added as optional section |
| Existing NOW.md format unchanged | Workflow context added to observations only |

### Graceful Degradation

```markdown
## If Life System Missing

Workflow commands:
- Skip life context query
- Use standard confidence assessment
- No pattern-informed adjustments

## If Workflow System Missing

Life commands:
- Skip workflow context query
- No blocked workflow detection
- No jump pattern detection
- All other features work normally

## If Both Present

Full integration:
- Cross-system context in all queries
- All triggers active
- Unified analytics
```

---

## Future Extensions

### Potential Enhancements (Not in v1)

| Enhancement | Description | Complexity |
|-------------|-------------|------------|
| Unified `/status` command | Single command shows both systems | Medium |
| Automated mode switching | Workflow start → BUILD, workflow done → suggest HUMAN | Low |
| Pattern-based workflow templates | Common patterns get pre-configured workflows | High |
| Cross-project life patterns | Patterns that span multiple repos | Medium |
| Team accountability | Share patterns with teammates | Very High |

---

## Summary

This integration creates a **feedback loop** between development work and personal patterns:

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   Workflow Struggles ──────► Life Pattern Detection         │
│         ▲                            │                      │
│         │                            ▼                      │
│   Informed Confidence ◄────── Active Patterns               │
│         │                            │                      │
│         ▼                            ▼                      │
│   Better Planning ──────────► Better Outcomes               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

The systems remain independent but become **mutually reinforcing** when both are present.

---

*End of Workflow Integration Specification v1.0*
