# Schema: Room

A spatial area in the home.

## File Location

`home/rooms/<id>.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | kebab-case unique ID |
| `name` | string | yes | Display name |
| `floor` | integer | no | Floor level (0 = ground) |
| `type` | enum | no | Room type (see below) |
| `dimensions` | object | no | Approximate size |
| `dimensions.length_m` | number | no | |
| `dimensions.width_m` | number | no | |
| `dimensions.height_m` | number | no | Ceiling height |
| `components` | list[string] | no | Component IDs in this room |
| `systems` | list[string] | no | System IDs touching this room |
| `issues` | list[string] | no | Open issue IDs |
| `finishes` | object | no | Walls, floor, ceiling notes |
| `finishes.walls` | string | no | |
| `finishes.floor` | string | no | |
| `finishes.ceiling` | string | no | |
| `notes` | string | no | |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## Room Types

`kitchen`, `bathroom`, `bedroom`, `living`, `dining`, `hallway`, `utility`, `garage`, `basement`, `attic`, `office`, `exterior`, `other`

## Example

```yaml
id: kitchen
name: Kitchen
floor: 0
type: kitchen
dimensions:
  length_m: 4.2
  width_m: 3.1
  height_m: 2.4
components:
  - kitchen-sink-faucet
  - kitchen-range
systems:
  - plumbing-supply
  - electrical-main
finishes:
  walls: painted drywall, sage green
  floor: engineered oak
  ceiling: painted drywall
created_at: 2025-06-01T10:00:00Z
updated_at: 2025-06-01T10:00:00Z
```
