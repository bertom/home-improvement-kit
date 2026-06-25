# Home Digital Twin

Your house as structured data — systems, rooms, components, issues, projects, and maintenance history.

## Setup

Copy `templates/` into your private home repository:

```bash
cp -r templates/* /path/to/my-home/home/
```

## Structure

```
home/
├── home.yaml              # Root metadata
├── systems/               # Functional systems
├── rooms/                 # Spatial areas
├── components/            # Permanent physical items
├── issues/                # Known problems
├── projects/
│   ├── active/            # In-flight work
│   └── archive/           # Completed/cancelled
└── maintenance/           # Append-only history
```

## Key Rules

- **Components are permanent** — they survive across projects
- **Projects are temporary** — archive when done
- **Maintenance is append-only** — never delete records
- **Unknown is valid** — use `status: unknown` until inspected

## Schemas

See [core/schemas/](../../core/schemas/).

## Examples

Fictional sample data in [examples/](examples/) for reference only.

## Privacy

This directory contains your home data. Do not commit to the public framework repository.
