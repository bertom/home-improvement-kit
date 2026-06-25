# Command: /inspect

Gather and present understanding of a room, system, or component.

## Syntax

```
/inspect <target>
/inspect kitchen
/inspect electrical-main
/inspect kitchen-sink-faucet
```

## Behavior

1. Resolve `<target>` to room, system, or component ID
2. Load entity and all linked entities
3. Present:
   - What is known
   - What is unknown (`status: unknown`, missing fields)
   - Linked issues and recent maintenance
   - Suggested next inspection steps for gaps

## Does Not

- Recommend purchases
- Start projects without user request

## Workflow

Partial [understand-before-act](../workflows/understand-before-act.md) through Model phase.

## Twin Updates

Update `last_reviewed` if user provides new information during inspect.

## Agent

Home Technical Partner or relevant specialist
