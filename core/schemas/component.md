# Schema: Component

A **permanent** physical item in the home. Components persist across projects.

## File Location

`home/components/<id>.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | kebab-case unique ID |
| `name` | string | yes | Display name |
| `category` | enum | yes | Component category (see below) |
| `located_in` | string | no | Room ID |
| `part_of` | string | no | Primary system ID |
| `manufacturer` | string | no | |
| `model` | string | no | |
| `serial_number` | string | no | Keep private if needed |
| `install_date` | date | no | When installed or first known |
| `warranty_expires` | date | no | |
| `expected_lifespan_years` | integer | no | For maintenance planning |
| `condition` | enum | no | `excellent`, `good`, `fair`, `poor`, `unknown` |
| `specifications` | object | no | Key-value technical specs |
| `maintenance_records` | list[string] | no | Maintenance record IDs |
| `issues` | list[string] | no | Open issue IDs |
| `notes` | string | no | |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## Categories

`appliance`, `fixture`, `structural`, `envelope`, `hvac`, `electrical`, `plumbing`, `finish`, `hardware`, `safety`, `other`

## Lifecycle Rules

- Components are **never deleted** — mark `condition: poor` and add notes if removed
- When replaced, add maintenance record and update specs; link old record
- Projects reference components; completing a project updates component state

## Example

```yaml
id: kitchen-sink-faucet
name: Kitchen sink faucet
category: fixture
located_in: kitchen
part_of: plumbing-supply
manufacturer: Moen
model: "7594"
install_date: 2025-03-15
condition: good
specifications:
  finish: matte black
  holes: 1
maintenance_records:
  - maint-2025-03-15-faucet-install
created_at: 2025-03-15T14:00:00Z
updated_at: 2025-03-15T14:00:00Z
```
