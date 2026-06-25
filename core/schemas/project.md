# Schema: Project

A **temporary** effort to change, repair, or maintain the home. Projects archive when complete.

## File Location

- Active: `home/projects/active/<id>.yaml`
- Archived: `home/projects/archive/<id>.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | kebab-case unique ID |
| `title` | string | yes | Project name |
| `description` | string | no | Scope and intent |
| `status` | enum | yes | See status values |
| `priority` | enum | no | `high`, `medium`, `low` |
| `type` | enum | no | `repair`, `upgrade`, `renovation`, `maintenance`, `cosmetic` |
| `rooms` | list[string] | no | Affected room IDs |
| `systems` | list[string] | no | Affected system IDs |
| `components` | list[string] | no | Target component IDs |
| `issues` | list[string] | no | Issues this project addresses |
| `agents` | list[string] | no | Specialist roles involved |
| `phases` | list[object] | no | Planned phases |
| `decisions` | list[object] | no | Key decisions made |
| `tasks` | list[object] | no | Checklist items |
| `budget` | object | no | Estimated/actual |
| `budget.estimated` | number | no | |
| `budget.actual` | number | no | |
| `budget.currency` | string | no | ISO 4217 |
| `outcome` | string | no | Summary on completion |
| `maintenance_records` | list[string] | no | Records created by project |
| `started_at` | date | no | |
| `completed_at` | date | no | |
| `archived_at` | datetime | no | |
| `notes` | string | no | |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## Status Values

`draft`, `planning`, `approved`, `in_progress`, `blocked`, `completed`, `cancelled`

## Phase Object

```yaml
phases:
  - id: phase-1
    name: Demo and prep
    status: pending
    tasks:
      - id: task-1
        description: Shut off water supply
        done: false
```

## Decision Object

```yaml
decisions:
  - date: 2025-06-22
    question: "Replace cartridge or entire faucet?"
    choice: Replace cartridge first
    rationale: Lower cost; faucet body is sound
    made_by: user
```

## Archive Rules

On `status: completed`:

1. Write `outcome` and `completed_at`
2. Create maintenance records for physical changes
3. Resolve linked issues
4. Move file to `projects/archive/`
5. Update affected components

## Example

```yaml
id: replace-kitchen-faucet-2025
title: Replace kitchen faucet
status: completed
type: repair
rooms:
  - kitchen
components:
  - kitchen-sink-faucet
issues:
  - kitchen-faucet-leak
agents:
  - plumber
  - purchasing-advisor
outcome: Installed Moen 7594; leak resolved
completed_at: 2025-03-15
created_at: 2025-03-01T10:00:00Z
updated_at: 2025-03-15T16:00:00Z
```
