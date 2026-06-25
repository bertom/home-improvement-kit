# Command: /plan-project

Create a scoped project from a goal or diagnosed issue.

## Syntax

```
/plan-project <description>
/plan-project replace guest bath faucet
/plan-project --issue guest-bath-dripping-tap
```

## Behavior

1. Complete Diagnose if not already done
2. Follow [project-lifecycle](../workflows/project-lifecycle.md) intake and scope
3. Create `home/projects/active/<id>.yaml`
4. Present scope, phases, tasks, agents, budget band
5. Wait for explicit approval before `approved` status

## Options

| Flag | Effect |
|------|--------|
| `--issue <id>` | Link to existing issue |
| `--agent <role>` | Pre-assign specialist |

## Agent

Home Technical Partner (orchestrates specialists)
