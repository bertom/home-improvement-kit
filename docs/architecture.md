# Architecture

## Overview

Home Improvement Kit uses a **three-repository pattern** (which can be three directories in one private repo):

```
┌─────────────────────────────────────────────────────────────┐
│                    FRAMEWORK (public)                        │
│  core/ · agents/ · onboarding/ · principles/ · docs/         │
│  Schemas · Workflows · Commands · Prompts · Agent roles      │
└──────────────────────────┬──────────────────────────────────┘
                           │ references (read-only)
           ┌───────────────┴───────────────┐
           ▼                               ▼
┌──────────────────────┐       ┌──────────────────────┐
│  HOME DIGITAL TWIN   │       │ HUMAN OPERATING MODEL │
│  (private)           │       │ (private)             │
│  home/               │       │ human/                │
└──────────────────────┘       └──────────────────────┘
```

The framework never contains homeowner data. The twin and operating model never contain framework logic. Agents read all three at runtime.

## Data Model

### Entity Relationships

```
Home
 ├── Systems (HVAC, electrical, plumbing, envelope, structural, …)
 │    └── Components (permanent physical items)
 ├── Rooms
 │    └── Components (located in room)
 ├── Issues (linked to components/systems/rooms)
 ├── Projects (temporary; reference components)
 │    └── Tasks, decisions, outcomes
 └── Maintenance Records (append-only history)
```

### Cardinality Rules

| Entity | Lifetime | Mutable | Notes |
|--------|----------|---------|-------|
| Home | Permanent | Metadata only | One per repository |
| System | Permanent | Evolves slowly | Add subsystems as discovered |
| Room | Permanent | Layout may change | Renamed/merged with history note |
| Component | Permanent | Specs updated | Serial numbers, install dates |
| Issue | Until resolved | Status changes | May spawn projects |
| Project | Temporary | Active → archived | Never delete; archive with outcome |
| Maintenance Record | Permanent | Append-only | Never edit; correct with new entry |

### Projects vs Components

```
Project: "Replace kitchen faucet" (2025-Q2)
  ├── references → Component: kitchen-sink-faucet
  ├── creates → Maintenance Record: installed Moen 7594
  └── on complete → Issue "dripping faucet" resolved

Component: kitchen-sink-faucet (permanent)
  ├── located_in → Room: kitchen
  ├── part_of → System: plumbing-supply
  └── history → [Maintenance Records…]
```

## Agent Architecture

### Context Assembly

Before every agent response, assemble context in this order:

1. **Framework principles** — `principles/principles.md`
2. **Agent role definition** — `agents/<role>.md`
3. **Base system prompt** — `core/prompts/base-system.md`
4. **Home Digital Twin** — relevant slices (not necessarily entire twin)
5. **Human Operating Model** — communication and decision preferences
6. **Active project/issue context** — if session is scoped

### Agent Hierarchy

```
Home Technical Partner (orchestrator)
  ├── invokes → Trade specialists (carpenter, electrician, …)
  ├── invokes → Maintenance Planner
  ├── invokes → Purchasing Advisor
  └── coordinates → Digital Twin updates
```

The Home Technical Partner is the default entry point. Specialists are invoked when domain depth is needed. All specialists receive full home + human context.

### Orchestration Flow

```mermaid
flowchart TD
    A[User message] --> B{Onboarded?}
    B -->|No| C[Onboarding workflow]
    B -->|Yes| D[Home Technical Partner]
    D --> E{Needs specialist?}
    E -->|Yes| F[Specialist agent]
    E -->|No| G[Understand mode]
    F --> G
    G --> H[Diagnose]
    H --> I[Recommend default]
    I --> J{User consents}
    J -->|Yes| K[Act / plan project]
    J -->|No| L[Refine understanding]
    K --> M[Update Digital Twin]
    L --> G
```

## Workflows

Canonical workflows live in `core/workflows/`:

| Workflow | Trigger | Outcome |
|----------|---------|---------|
| `understand-before-act` | Any new question | System model + diagnosis |
| `onboarding` | New home/user | Populated twin + operating model |
| `project-lifecycle` | New project | Scoped plan → execution → archive |
| `maintenance-cycle` | Scheduled / triggered | Maintenance records + issue updates |
| `digital-twin-update` | After any significant action | Consistent twin state |

## Commands

Commands are structured invocations (similar to Cursor slash commands). Defined in `core/commands/`:

| Command | Purpose |
|---------|---------|
| `/onboard` | Run full onboarding |
| `/inspect <target>` | Gather understanding of room/system/component |
| `/diagnose <issue>` | Root-cause analysis |
| `/plan-project <description>` | Create scoped project |
| `/recommend <goal>` | Default-path recommendation |
| `/update-twin` | Structured twin update |
| `/maintain` | Maintenance planner entry point |

## Schemas

All entities are defined in `core/schemas/`. Templates for instance data are in `home/templates/` and `human/templates/`.

Schemas use YAML with documented fields. Validation can be added via JSON Schema derivatives later; the markdown schema docs are the source of truth for v1.

## File Conventions

### Naming

- IDs: `kebab-case` (e.g. `main-electrical-panel`)
- Dates: ISO 8601 (`2025-06-25`)
- Status enums: lowercase (`open`, `in_progress`, `resolved`, `archived`)

### Directory Layout (private home repo)

```
my-home/
├── home/
│   ├── home.yaml
│   ├── systems/
│   ├── rooms/
│   ├── components/
│   ├── issues/
│   ├── projects/
│   │   └── active/
│   │   └── archive/
│   └── maintenance/
├── human/
│   └── operating-model.yaml
└── .hik/                      # optional: agent session notes
    └── sessions/
```

### Linking

Entities reference each other by ID, not path. Example:

```yaml
# components/kitchen-sink-faucet.yaml
id: kitchen-sink-faucet
located_in: kitchen
part_of: plumbing-supply
```

## Extension Points

| Extension | Location | Guidelines |
|-----------|----------|------------|
| New trade agent | `agents/` | Must declare specialty scope + twin dependencies |
| New schema field | `core/schemas/` | Backward compatible; document migration |
| New workflow | `core/workflows/` | Must end with twin update or explicit N/A |
| New command | `core/commands/` | Must map to a workflow |
| Regional variants | `core/regions/` (future) | Code, climate, material norms |

## Security & Privacy

- **Twin and operating model stay private.** Never commit to the public framework repo.
- **No cloud requirement.** The framework is files; run with any local or self-hosted AI.
- **Append-only maintenance history** preserves audit trail without destructive edits.

## Versioning

- Framework: semver in `core/VERSION`
- Twin: `home.yaml` includes `schema_version` for migration
- Operating model: `operating-model.yaml` includes `schema_version`

When schema versions diverge, migration guides belong in `docs/migrations/`.
