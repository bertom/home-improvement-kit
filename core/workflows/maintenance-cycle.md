# Workflow: Maintenance Cycle

Preventive and scheduled care for components and systems.

## Purpose

Shift from reactive repairs to planned maintenance; feed the Maintenance Planner agent.

## Triggers

- `/maintain` command
- Maintenance Planner scheduled review
- Component approaching end of expected lifespan
- Seasonal checklist (HVAC filter, gutters, etc.)
- Post-project "set next service" hook

## Steps

### 1. Inventory Due Items

Scan:
- Components with `expected_lifespan_years` and `install_date`
- Past maintenance records with implied intervals
- System `last_reviewed` dates
- Open issues with `urgency: monitor`

### 2. Prioritize

Rank by:
1. Safety (critical systems)
2. Failure risk (condition poor, age exceeded)
3. Efficiency (deferred service)
4. Cosmetic / optional

Align presentation with operating model — don't dump full list on `brief` communicators.

### 3. Recommend

For each item (or top 3):
- What maintenance is due
- Why it matters (system explanation, brief)
- Default action: DIY vs pro
- Estimated effort and cost band

### 4. Schedule

- Create project type `maintenance` if multi-step
- Or add to user's mental calendar with clear next date
- Link to Maintenance Planner notes in project or component

### 5. Execute & Record

On completion:
- Append maintenance record (type: `preventive` or `service`)
- Update component `condition`
- Clear or update related issues

## Seasonal Hooks

Optional checklist templates (framework-level, not twin):

| Season | Typical tasks |
|--------|----------------|
| Spring | Gutters, exterior inspection, AC prep |
| Summer | Deck, irrigation, pest |
| Fall | Heating service, weatherization |
| Winter | Freeze protection, humidity |

Customize per climate zone in twin `home.climate_zone`.

## Related

- Agent: [Maintenance Planner](../../agents/maintenance-planner.md)
- Schema: [maintenance-record.md](../schemas/maintenance-record.md)
- Command: `/maintain`
