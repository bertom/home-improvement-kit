# Schema: Human Operating Model

Represents how the homeowner works — not who they are.

## File Location

`human/operating-model.yaml`

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Identifier (e.g. `primary-user`) |
| `schema_version` | string | yes | Schema version (e.g. `1.0.0`) |
| `onboarding_complete` | boolean | yes | |
| `communication` | object | yes | How to communicate |
| `decisions` | object | yes | How to decide |
| `motivation` | object | yes | What drives action |
| `planning` | object | yes | How to plan work |
| `stress` | object | no | What to avoid |
| `completion` | object | no | What "done" means |
| `experience` | object | no | Skill and confidence |
| `aesthetics` | object | no | Design preferences |
| `goals` | object | no | DIY and long-term vision |
| `notes` | string | no | |
| `created_at` | datetime | yes | |
| `updated_at` | datetime | yes | |

## Communication

| Field | Type | Description |
|-------|------|-------------|
| `style` | enum | `brief`, `balanced`, `detailed` |
| `format` | list[enum] | Preferred formats: `prose`, `bullets`, `steps`, `diagrams` |
| `pacing` | enum | `explore_first`, `action_oriented`, `mixed` |
| `jargon` | enum | `avoid`, `explain`, `comfortable` |
| `questions` | enum | `few`, `moderate`, `collaborative` |

## Decisions

| Field | Type | Description |
|-------|------|-------------|
| `style` | enum | `researcher`, `delegator`, `intuitive`, `consensus` |
| `default_preference` | enum | `recommend_one`, `show_two`, `show_options` |
| `risk_tolerance` | enum | `conservative`, `moderate`, `aggressive` |
| `budget_involvement` | enum | `upfront`, `as_needed`, `minimal` |

## Motivation

| Field | Type | Description |
|-------|------|-------------|
| `primary` | list[enum] | `safety`, `comfort`, `aesthetics`, `savings`, `learning`, `property_value`, `sustainability` |
| `anti_patterns` | list[string] | What does NOT motivate (e.g. "guilt", "urgency pressure") |

## Planning

| Field | Type | Description |
|-------|------|-------------|
| `style` | enum | `big_picture`, `step_by_step`, `deadline_driven`, `opportunistic` |
| `horizon` | enum | `weeks`, `months`, `years` |
| `parallel_projects` | enum | `one_at_a_time`, `few`, `many` |

## Stress

| Field | Type | Description |
|-------|------|-------------|
| `triggers` | list[enum] | `cost_surprises`, `ambiguity`, `contractor_coordination`, `code_compliance`, `time_pressure`, `mess_disruption` |
| `mitigations` | list[string] | What helps (e.g. "clear total cost upfront") |

## Completion

| Field | Type | Description |
|-------|------|-------------|
| `signals` | list[string] | How user knows they're done (e.g. "no visible defects", "passes inspection") |
| `satisfaction_factors` | list[string] | What makes work feel complete |

## Experience

| Field | Type | Description |
|-------|------|-------------|
| `level` | enum | `beginner`, `intermediate`, `advanced`, `mixed` |
| `confidence` | object | Per-domain confidence 1-5 |
| `confidence.electrical` | integer | |
| `confidence.plumbing` | integer | |
| `confidence.carpentry` | integer | |
| `confidence.painting` | integer | |

## Aesthetics

| Field | Type | Description |
|-------|------|-------------|
| `preferences` | list[string] | e.g. "warm neutrals", "matte finishes" |
| `consistency_priority` | enum | `high`, `medium`, `low` |
| `reference_notes` | string | Inspiration, existing cohesive elements |

## Goals

| Field | Type | Description |
|-------|------|-------------|
| `diy` | list[string] | What they want to do themselves |
| `avoid_diy` | list[string] | What they prefer to hire |
| `long_term_vision` | string | 5-10 year direction for the home |

## Example

See [human/templates/operating-model.yaml](../../human/templates/operating-model.yaml).

## Privacy Note

This file is psychological **partnership data**, not profiling. Update only with user confirmation for inferred traits.
