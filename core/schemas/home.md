# Schema: Home

Root entity for the Home Digital Twin.

## File Location

`home/home.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Unique identifier (e.g. `my-home`) |
| `schema_version` | string | yes | Twin schema version (e.g. `1.0.0`) |
| `name` | string | no | Display name |
| `house_type` | enum | yes | See house types below |
| `year_built` | integer | no | Original construction year |
| `square_meters` | number | no | Approximate floor area |
| `stories` | integer | no | Number of floors |
| `construction` | string | no | Frame, masonry, etc. |
| `climate_zone` | string | no | For maintenance and envelope context |
| `address` | object | no | Optional; keep private |
| `address.street` | string | no | |
| `address.city` | string | no | |
| `address.region` | string | no | State/province |
| `address.postal_code` | string | no | |
| `address.country` | string | no | |
| `occupancy` | enum | no | `primary`, `secondary`, `rental` |
| `onboarding_complete` | boolean | yes | `false` until user confirms onboarding |
| `onboarding_date` | date | no | ISO 8601 |
| `notes` | string | no | Freeform; prefer structured entities |
| `budget_philosophy` | enum | no | See budget philosophy |
| `tools_owned` | list[string] | no | IDs or names of significant tools |
| `renovation_history` | list[object] | no | Summary of past major work |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## House Types

- `detached` — Standalone house
- `semi_detached` — Duplex / semi
- `terraced` — Row house
- `apartment` — Flat in building
- `condo` — Owned unit, shared structure
- `cottage` — Seasonal/smaller secondary
- `other`

## Budget Philosophy

- `minimize_cost` — Lowest viable cost
- `value_focused` — Balance cost and longevity
- `quality_first` — Pay for durability and fit
- `phased_investment` — Spread spending over time
- `unsure` — To be discovered in onboarding

## Renovation History Entry

```yaml
renovation_history:
  - year: 2019
    scope: "Kitchen remodel"
    summary: "New cabinets, countertops, relocated sink"
    contractor: false
    notes: ""
```

## Example

See [home/templates/home.yaml](../../home/templates/home.yaml).
