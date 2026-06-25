# Onboarding: Home Questions

Discovery guide for the Home Digital Twin. Ask conversationally — not all at once.

## 1. House Type & Basics

| Topic | Questions | Maps to |
|-------|-----------|---------|
| Type | What kind of home is it? Detached, apartment, row house? | `home.house_type` |
| Age | When was it built? Any idea of original vs renovated? | `home.year_built` |
| Size | Rough floor area or number of rooms? | `home.square_meters`, rooms |
| Stories | How many floors? Basement/attic? | `home.stories` |
| Construction | Wood frame, brick, concrete? | `home.construction` |
| Climate | Region or climate you experience (cold winters, humid, etc.) | `home.climate_zone` |
| Occupancy | Primary home, second home, rental? | `home.occupancy` |

## 2. Rooms

| Topic | Questions | Maps to |
|-------|-----------|---------|
| List | Walk me through the rooms — names and floors | `home/rooms/*.yaml` |
| Layout | Anything unusual? Open plan, converted garage? | `room.notes` |
| Finishes | Any finishes you care about matching? | `room.finishes` |

**Tip:** Create room stubs with just `id`, `name`, `floor` — detail comes later.

## 3. Systems

For each major system, ask what they know:

| System | Starter questions |
|--------|-------------------|
| **HVAC** | How is the home heated/cooled? Boiler, furnace, heat pump, radiators? |
| **Electrical** | Know your panel amperage? Any upgrades? GFCI where? |
| **Plumbing supply** | Municipal water or well? Water heater type and age? |
| **Plumbing waste** | Sewer or septic? Any drainage issues? |
| **Envelope** | Roof age? Window type? Known insulation? |
| **Structural** | Any known movement, cracks, or past structural work? |

Map to `home/systems/*.yaml` with `status: known`, `partial`, or `unknown`.

## 4. Known Issues

| Topic | Questions | Maps to |
|-------|-----------|---------|
| Active | Anything broken, leaking, not working right? | `home/issues/*.yaml` |
| Deferred | Anything you've been putting off? | issues, `urgency` |
| Recurring | Problems that keep coming back? | `symptoms`, `hypothesis` |
| Safety | Any concerns about electrical, gas, mold, structure? | `severity: critical/high` |

## 5. Previous Renovations

| Topic | Questions | Maps to |
|-------|-----------|---------|
| Major work | Kitchen/bath remodels, additions, rewiring, re-roofing? | `home.renovation_history` |
| DIY history | Significant projects you did yourself? | maintenance records |
| Permits | Anything with permits / inspections? | `notes` |
| Surprises | Past projects that went wrong? | informs operating model later |

## 6. Maintenance History

| Topic | Questions | Maps to |
|-------|-----------|---------|
| HVAC service | Last boiler/furnace/AC service? | `maintenance/` |
| Appliances | Recent replacements (water heater, etc.)? | `components/` |
| Exterior | Gutters, roof repairs, painting? | maintenance |
| Records | Do you have invoices, manuals, photos? | `notes` — optional paths |

High-level is fine; detail accumulates over time.

## 7. Tools Owned

| Topic | Questions | Maps to |
|-------|-----------|---------|
| Hand/power tools | What tools do you have for home work? | `home.tools_owned` |
| Ladders, safety | Ladder height? PPE? | `tools_owned`, notes |
| Gaps | Tools you've wished you had? | informs recommendations |

## 8. Budget Philosophy

| Topic | Questions | Maps to |
|-------|-----------|---------|
| Approach | When spending on the house, do you optimize for cost, value, or quality? | `home.budget_philosophy` |
| Phasing | Prefer to spread projects over years? | `phased_investment` |
| Surprises | How do you handle unexpected repair costs? | informs operating model |

Present options:
- **Minimize cost** — cheapest viable fix
- **Value focused** — balance cost and longevity
- **Quality first** — pay for durability
- **Phased investment** — deliberate spread over time

## Agent Notes

- Photo requests are optional but valuable for components
- Never require serial numbers during onboarding
- Unknown systems are first-class — mark and move on
