# Command: /onboard

Run the full onboarding workflow for home and user.

## Syntax

```
/onboard
/onboard home
/onboard user
/onboard resume
```

## Behavior

| Variant | Action |
|---------|--------|
| `/onboard` | Full workflow: home discovery → user discovery → confirmation |
| `/onboard home` | Home discovery only |
| `/onboard user` | User discovery only |
| `/onboard resume` | Continue interrupted onboarding |

## Workflow

Follow [core/workflows/onboarding.md](../workflows/onboarding.md).

## Outputs

- `home/home.yaml` and initial twin entities
- `human/operating-model.yaml`
- `onboarding_complete: true` after user confirmation

## Agent

Home Technical Partner (default)
