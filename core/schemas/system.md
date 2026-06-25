# Schema: System

A major functional system in the home (HVAC, electrical, plumbing, etc.).

## File Location

`home/systems/<id>.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | kebab-case unique ID |
| `name` | string | yes | Human-readable name |
| `type` | enum | yes | System type (see below) |
| `description` | string | no | Overview of the system |
| `status` | enum | yes | `known`, `partial`, `unknown` |
| `components` | list[string] | no | Component IDs in this system |
| `rooms_served` | list[string] | no | Room IDs |
| `issues` | list[string] | no | Open issue IDs |
| `last_reviewed` | date | no | Last understanding pass |
| `notes` | string | no | |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## System Types

- `hvac` — Heating, ventilation, air conditioning
- `electrical` — Power distribution, lighting circuits
- `plumbing_supply` — Fresh water
- `plumbing_waste` — Drainage, sewage
- `plumbing_gas` — Gas distribution
- `envelope` — Roof, walls, windows, insulation
- `structural` — Foundation, framing, load-bearing
- `security` — Locks, alarms, cameras
- `network` — Data, smart home backbone
- `landscape` — Exterior drainage, irrigation
- `other`

## Status

- `known` — Adequately documented for recommendations
- `partial` — Some gaps remain
- `unknown` — Placeholder; needs inspection

## Example

```yaml
id: electrical-main
name: Main Electrical System
type: electrical
description: 100A panel, mostly copper wiring, upgraded 2005
status: partial
components:
  - main-electrical-panel
  - kitchen-gfci-circuit
rooms_served:
  - kitchen
  - living-room
  - primary-bedroom
issues:
  - panel-capacity-concern
last_reviewed: 2025-06-01
created_at: 2025-06-01T10:00:00Z
updated_at: 2025-06-01T10:00:00Z
```
