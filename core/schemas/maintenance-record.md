# Schema: Maintenance Record

Append-only history of work performed on the home.

## File Location

`home/maintenance/<id>.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | kebab-case unique ID (e.g. `maint-2025-03-15-faucet`) |
| `date` | date | yes | When work was performed |
| `title` | string | yes | Short description |
| `description` | string | no | What was done |
| `type` | enum | yes | `repair`, `replacement`, `inspection`, `service`, `upgrade`, `preventive` |
| `performed_by` | enum | yes | `self`, `contractor`, `mixed` |
| `contractor` | string | no | Company name if applicable |
| `components` | list[string] | no | Affected component IDs |
| `systems` | list[string] | no | Affected system IDs |
| `rooms` | list[string] | no | Affected room IDs |
| `project` | string | no | Source project ID if any |
| `parts_used` | list[object] | no | Materials/parts |
| `cost` | object | no | |
| `cost.amount` | number | no | |
| `cost.currency` | string | no | |
| `outcome` | enum | yes | `success`, `partial`, `failed`, `deferred` |
| `follow_up` | string | no | Recommended next steps |
| `photos` | list[string] | no | Paths to photos (private repo) |
| `notes` | string | no | |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## Immutability

Maintenance records are **append-only**. To correct an error, add a new record referencing the original:

```yaml
notes: "Corrects maint-2024-01-01-panel: actual amperage is 100A not 125A"
```

## Parts Object

```yaml
parts_used:
  - name: Moen 7594 faucet
    sku: "7594BL"
    quantity: 1
    supplier: local hardware
```

## Example

```yaml
id: maint-2025-03-15-faucet-install
date: 2025-03-15
title: Installed new kitchen faucet
description: Removed old single-handle faucet; installed Moen 7594 matte black
type: replacement
performed_by: self
components:
  - kitchen-sink-faucet
rooms:
  - kitchen
project: replace-kitchen-faucet-2025
parts_used:
  - name: Moen 7594
    sku: "7594BL"
    quantity: 1
outcome: success
created_at: 2025-03-15T16:00:00Z
updated_at: 2025-03-15T16:00:00Z
```
