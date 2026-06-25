# Separation of Concerns

Home Improvement Kit depends on strict boundaries between three layers. Violating these boundaries causes privacy leaks, unmaintainable forks, or agents that optimize for the wrong thing.

## The Three Layers

### Framework

**Contains:** Schemas, workflows, commands, prompts, agent role definitions, principles, documentation.

**Must not contain:** Addresses, names, serial numbers, photos, budgets, personal preferences, session history.

**Owned by:** The open-source community. Versioned, reviewed, portable.

**Changes when:** The model of how homes and humans should be represented improves for everyone.

### Home Digital Twin

**Contains:** Everything about the physical house — systems, rooms, components, issues, projects, maintenance history, tools owned, budget philosophy (as it applies to the house).

**Must not contain:** Agent prompts, workflow logic, reusable schemas, framework version code.

**Owned by:** The homeowner. Private by default.

**Changes when:** Something about the house is discovered, changes, or is completed.

### Human Operating Model

**Contains:** How this person works — decision style, communication, motivation, stress triggers, planning style, completion signals, aesthetic preferences, DIY goals.

**Must not contain:** Trade knowledge, diagnostic procedures, schema definitions, other households' data.

**Owned by:** The homeowner. Private by default.

**Changes when:** The person learns something about how they work, or explicitly updates preferences.

## Why Separation Matters

| If mixed… | Problem |
|-----------|---------|
| Personal data in framework | Privacy leak on every fork/PR |
| Framework logic in twin | Can't upgrade framework without migration pain |
| House facts in operating model | Recommendations ignore physical reality |
| Psychology in twin | Agents conflate "user wants cheap" with "this pipe is copper" |

## Agent Read Order

Agents always read:

1. Framework (how to behave)
2. Twin (what exists)
3. Operating model (how to communicate and propose)

Agents write only to:

- Twin (house facts, projects, maintenance)
- Operating model (preference updates, never inferred without confirmation)

Agents never write to the framework during normal operation.

## Inference Boundaries

| Observation | Twin | Operating Model | Requires confirmation |
|-------------|------|-----------------|----------------------|
| "Kitchen has gas range" | ✓ | | No (factual) |
| "User seems stressed by cost" | | ✓ | Yes |
| "User prefers brief answers" | | ✓ | Yes (or explicit setting) |
| "Panel is 100A" | ✓ | | No (if verified) |
| "User is a researcher decision style" | | ✓ | Yes |

**Rule:** Psychological inferences are suggestions until the user confirms. Physical facts can be recorded when evidenced (photo, label, inspection) or stated by the user.

## Multi-Home Support

One framework install, many home repositories. Each home repo has its own twin and (optionally shared) operating model — a property manager might separate twins per building but use one operating model.

## Forking vs Extending

| Want to… | Do this |
|----------|---------|
| Add a regional electrical code guide | Contribute to `core/regions/` in framework |
| Track wine cellar separately | Add a system in *your* twin |
| New agent for landscaping | Add `agents/landscaper.md` to framework (or local override) |
| Custom onboarding for condos | Extend `onboarding/` in framework with a variant workflow |

Local overrides are fine in a private repo under `.hik/overrides/` — but document them so framework upgrades don't silently conflict.

## Checklist for Contributors

Before opening a PR to the framework:

- [ ] No real addresses, names, or identifiable home details
- [ ] Examples use `examples/` with clearly fictional data
- [ ] Schemas are generic, not tailored to one house
- [ ] Agent prompts don't embed user psychology (they *read* it at runtime)

Before committing your home repo:

- [ ] No copies of framework source (reference/submodule instead)
- [ ] `.gitignore` excludes secrets, contractor contracts if desired
- [ ] Twin IDs don't include personal names (use `primary-bedroom` not `janes-room` if sharing)
