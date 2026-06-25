# Command: /recommend

Provide a single default recommendation for a goal or purchase.

## Syntax

```
/recommend <goal>
/recommend kitchen faucet replacement
/recommend ev-charger for garage
```

## Prerequisites

- Diagnosis complete OR goal is straightforward (e.g. "annual HVAC filter")
- Relevant twin context loaded

## Behavior

1. Run Recommend phase of [understand-before-act](../workflows/understand-before-act.md)
2. Output **one primary recommendation** with:
   - What to get/do
   - Why this default (system fit, budget philosophy, consistency)
   - Compatibility with existing components
   - Rough cost and effort
   - One alternative only if trade-off is significant

3. Invoke Purchasing Advisor for material specifics if needed

## Does Not

- Present option catalogs
- Purchase on user's behalf

## Agent

Home Technical Partner + Purchasing Advisor
