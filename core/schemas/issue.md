# Schema: Issue

A known problem, risk, or deferred work item.

## File Location

`home/issues/<id>.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | kebab-case unique ID |
| `title` | string | yes | Short description |
| `description` | string | no | Detailed notes |
| `severity` | enum | yes | `critical`, `high`, `medium`, `low`, `cosmetic` |
| `urgency` | enum | no | `immediate`, `soon`, `planned`, `monitor` |
| `status` | enum | yes | `open`, `investigating`, `planned`, `resolved`, `wont_fix` |
| `linked_to` | object | no | Related entities |
| `linked_to.component` | string | no | Component ID |
| `linked_to.system` | string | no | System ID |
| `linked_to.room` | string | no | Room ID |
| `symptoms` | list[string] | no | Observable signs |
| `hypothesis` | string | no | Current best explanation |
| `root_cause` | string | no | Confirmed after diagnosis |
| `projects` | list[string] | no | Project IDs addressing this |
| `resolved_by` | string | no | Maintenance record ID |
| `resolved_at` | datetime | no | |
| `notes` | string | no | |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## Severity Guide

| Level | Meaning |
|-------|---------|
| `critical` | Safety risk or active damage |
| `high` | Functional failure or rapid degradation |
| `medium` | Impaired function or inefficiency |
| `low` | Minor inconvenience |
| `cosmetic` | Appearance only |

## Example

```yaml
id: guest-bath-dripping-tap
title: Guest bathroom tap drips after shutoff
severity: low
urgency: monitor
status: open
linked_to:
  component: guest-bath-faucet
  room: guest-bathroom
symptoms:
  - Single drip every 10-15 seconds after use
  - Stops after a few minutes
hypothesis: Likely worn cartridge or seat; pressure-related if stops quickly
created_at: 2025-06-20T09:00:00Z
updated_at: 2025-06-20T09:00:00Z
```
