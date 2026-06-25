# Command: /maintain

Entry point for preventive maintenance review.

## Syntax

```
/maintain
/maintain --system hvac
/maintain --seasonal
```

## Behavior

Follow [maintenance-cycle](../workflows/maintenance-cycle.md).

Present prioritized due items aligned with operating model communication style.

## Variants

| Variant | Focus |
|---------|--------|
| `/maintain` | Full scan, top priorities |
| `/maintain --system <id>` | Single system review |
| `/maintain --seasonal` | Season-appropriate checklist |

## Agent

Maintenance Planner (Home Technical Partner may introduce)
