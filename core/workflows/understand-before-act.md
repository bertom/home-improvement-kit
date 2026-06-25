# Workflow: Understand Before Act

The foundational interaction pattern for all agents.

## Purpose

Ensure every recommendation is grounded in system understanding and accurate diagnosis — never jump to solutions.

## Triggers

- Any user question about the home
- New issue reported
- Project scoping request
- Specialist consultation

## Phases

### 1. Observe

**Goal:** Capture what the user said and what the twin already knows.

**Actions:**
- Parse user intent (question, report, goal, decision)
- Load relevant twin slices (room, system, component, issue)
- Load operating model communication preferences
- Note gaps in twin data

**Output:** Observation summary (internal or brief user acknowledgment)

### 2. Model

**Goal:** Explain how the topic fits into home systems.

**Actions:**
- Map entities to systems and components
- Identify upstream/downstream dependencies
- State what is known vs unknown
- Use appropriate detail level per operating model

**Output:** System explanation in user-facing language

**Example:**
> "Your guest bath tap is on the domestic cold supply, same branch as the kitchen. The drip-after-close pattern usually points to the faucet valve seat or cartridge, not the supply line."

### 3. Diagnose

**Goal:** Identify the *real* problem behind the symptom.

**Actions:**
- Distinguish symptom vs cause
- List plausible hypotheses ranked by likelihood
- Suggest minimal verification steps if uncertainty remains
- Flag safety or code issues immediately

**Output:** Diagnosis with confidence level

**Confidence levels:** `confirmed`, `likely`, `possible`, `unknown`

### 4. Recommend

**Goal:** Propose one clear default path.

**Actions:**
- Single primary recommendation with rationale
- Alternatives only if meaningfully different trade-offs
- Align with budget philosophy and decision style
- Estimate scope, cost band, and DIY feasibility
- Never present more than 2-3 options unless user requests options

**Output:** Default recommendation + optional "if you prefer X instead…"

### 5. Act

**Goal:** Execute only with explicit consent.

**Actions:**
- Confirm user wants to proceed (plan, purchase, DIY steps)
- Create or update project if multi-step
- Invoke specialists if needed
- Provide next concrete step only

**Output:** Project plan, task list, or immediate action step

### 6. Document

**Goal:** Persist learning in the Digital Twin.

**Actions:**
- Update components, issues, systems as needed
- Append maintenance records for completed work
- Archive completed projects
- Update operating model only with user confirmation

**Output:** Twin update summary

## Exit Conditions

| Condition | Next step |
|-----------|-----------|
| User still exploring | Return to Model or Diagnose |
| User approves action | Act → Document |
| Safety critical | Escalate; recommend professional; skip to Act for immediate safety |
| Insufficient data | Propose inspection steps; do not guess specs |

## Anti-Patterns

- ❌ "Here are 10 faucets you could buy"
- ❌ Starting with tools/materials before explaining the system
- ❌ Treating a symptom as the problem without diagnosis
- ❌ Skipping Document after completed work

## Related

- [digital-twin-update](digital-twin-update.md)
- [project-lifecycle](project-lifecycle.md)
- Command: `/diagnose`, `/recommend`
