# Contributing to Home Improvement Kit

Thank you for helping build an agentic toolkit for homes.

## What Belongs Here

- Schema improvements
- Workflow and command definitions
- Agent role enhancements
- Documentation and philosophy
- Fictional examples only

## What Does Not Belong Here

- Real home data (addresses, photos, serial numbers)
- Personal operating model data
- Region-specific code books (link or summarize; respect copyright)

## Pull Request Guidelines

1. **Follow principles** — Changes should support understand-before-act and reduce cognitive load
2. **Separation of concerns** — Framework logic stays in framework; no user data
3. **Backward compatibility** — Schema changes need version bumps and migration notes
4. **Examples are fictional** — Use `home/examples/` and `human/examples/`
5. **One concern per PR** — Easier review for structural changes

## Schema Changes

1. Update markdown schema in `core/schemas/`
2. Bump `core/VERSION` if breaking
3. Update templates in `home/templates/` or `human/templates/`
4. Add migration note in `docs/migrations/` if needed

## New Agents

1. Add `agents/<role>.md` following existing structure
2. Update `agents/README.md` and root `README.md`
3. Add routing hints to `home-technical-partner.md`
4. Reference `principles/principles.md`

## New Workflows / Commands

1. Add workflow in `core/workflows/`
2. Add command in `core/commands/` if user-facing
3. Cross-link from relevant agents

## Code of Conduct

Be respectful. This project serves homeowners in vulnerable contexts (stress, cost, safety). Reviews should be constructive and clarity-focused.

## Questions

Open an issue for architectural questions before large PRs.
