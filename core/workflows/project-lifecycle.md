# Workflow: Project Lifecycle

Manage temporary projects from draft through archive.

## Purpose

Scope work, execute with clarity, and leave permanent records in the twin when done.

## States

```
draft → planning → approved → in_progress → completed → archived
                    ↓              ↓
                cancelled      blocked → in_progress
```

## Triggers

- User describes desired work
- Issue requires multi-step resolution
- `/plan-project` command

## Steps

### 1. Intake

- Run [understand-before-act](understand-before-act.md) through Diagnose
- Confirm problem and success criteria
- Identify affected rooms, systems, components

### 2. Scope (status: `draft` → `planning`)

Create `home/projects/active/<id>.yaml`:

- Title, description, type
- Linked issues, components, systems, rooms
- Assign relevant agents
- Estimate phases and tasks
- Budget range if applicable

Present scope for approval. One project at a time if operating model says `one_at_a_time`.

### 3. Approve (status: `planning` → `approved`)

User explicitly approves scope. Adjust per feedback.

### 4. Execute (status: `approved` → `in_progress`)

- Work one phase at a time
- Record decisions in project file
- Invoke specialists as needed
- Update task completion
- If blocked, set `blocked` with reason

### 5. Complete (status: `in_progress` → `completed`)

- Verify completion signals from operating model
- Write `outcome` summary
- Create maintenance record(s)
- Update component specs/condition
- Resolve linked issues
- Set `completed_at`

### 6. Archive

- Move to `home/projects/archive/`
- Set `archived_at`
- Run [digital-twin-update](digital-twin-update.md)

## Rules

- Projects never delete — cancel with reason
- Components outlive projects
- Multiple projects may reference same component — coordinate timing
- Document decisions, not just outcomes

## Related

- Schema: [project.md](../schemas/project.md)
- Command: `/plan-project`
