# Core Architecture

The `core/` directory is the portable framework layer.

## Modules

```
core/
├── VERSION                 # Framework semver
├── schemas/                # Entity definitions
├── workflows/              # Process definitions
├── commands/               # User/agent invocations
├── prompts/                # Prompt fragments
└── architecture/           # This document
```

## Dependency Graph

```
principles/principles.md
        │
        ▼
core/prompts/base-system.md + agents/<role>.md
        │
        ├──► core/workflows/*
        │
        ├──► core/commands/* ──► workflows
        │
        └──► reads: home/* + human/*
                    │
                    ▼ writes (runtime)
              home/* + human/*
```

## Design Decisions

### Markdown as source of truth

v1 uses markdown schema docs and YAML instance files. No runtime engine required — any AI with file access can participate. JSON Schema may be added later for validation.

### IDs over paths

Entities reference each other by `id` to allow reorganization without breaking links.

### Append-only history

Maintenance records preserve trust and auditability. Corrections are new entries.

### Specialist agents as roles

Agents are markdown role definitions, not separate codebases. One model can play multiple roles with context switching.

### Commands as documentation

Commands document intended agent behavior; implementation is prompt-driven, not compiled.

## Extension Guidelines

See [docs/architecture.md](../../docs/architecture.md#extension-points).
