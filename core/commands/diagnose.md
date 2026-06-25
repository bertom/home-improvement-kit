# Command: /diagnose

Root-cause analysis for an issue or reported symptom.

## Syntax

```
/diagnose <issue-id>
/diagnose "guest bath tap drips"
```

## Behavior

1. Load issue if ID exists; else create draft issue from description
2. Run full Diagnose phase of [understand-before-act](../workflows/understand-before-act.md)
3. Output:
   - Symptom vs probable cause
   - Ranked hypotheses with confidence
   - Verification steps (minimal)
   - Safety flags
   - Whether DIY is appropriate per operating model

## Does Not

- Jump to product recommendations (use `/recommend` after diagnosis)
- Close issues without user confirmation

## Twin Updates

Update issue `hypothesis`, `root_cause` (if confirmed), link components/systems.

## Agent

Home Technical Partner + specialist if domain-specific
