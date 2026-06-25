# Schemas

Canonical data model definitions for the Home Digital Twin and Human Operating Model.

## Twin Entities

| Schema | File | Lifetime |
|--------|------|----------|
| [Home](home.md) | `home/home.yaml` | Permanent |
| [System](system.md) | `home/systems/*.yaml` | Permanent |
| [Room](room.md) | `home/rooms/*.yaml` | Permanent |
| [Component](component.md) | `home/components/*.yaml` | Permanent |
| [Issue](issue.md) | `home/issues/*.yaml` | Until resolved |
| [Project](project.md) | `home/projects/**/*.yaml` | Temporary |
| [Maintenance Record](maintenance-record.md) | `home/maintenance/*.yaml` | Permanent (append-only) |

## Human Entity

| Schema | File |
|--------|------|
| [Operating Model](operating-model.md) | `human/operating-model.yaml` |

## Conventions

- IDs: `kebab-case`
- Dates: ISO 8601
- Cross-references by ID, not file path
- Templates: `home/templates/`, `human/templates/`
- Examples: `home/examples/`

## Schema Version

Current framework schema version: see [VERSION](../VERSION)

Twin files declare `schema_version` in root entities for migration support.
