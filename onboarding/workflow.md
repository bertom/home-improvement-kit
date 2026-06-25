# Onboarding Workflow

Discover the home and the human before making recommendations.

## Overview

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Home Discovery │ ──► │  User Discovery │ ──► │  Confirmation   │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                           │
                                                           ▼
                                                  ┌─────────────────┐
                                                  │ First Partnership│
                                                  └─────────────────┘
```

## Invocation

```
/onboard
```

Or ask: *"Let's onboard my home using Home Improvement Kit."*

## Phase 1: Home Discovery

**Guide:** [home-questions.md](home-questions.md)

**Agent behavior:**
- Conversational, not a form dump
- Accept "I don't know" — record gaps
- Create stub files for rooms and systems as they're named
- Flag safety issues immediately

**Outputs:**
- `home/home.yaml`
- `home/rooms/*.yaml`
- `home/systems/*.yaml`
- `home/issues/*.yaml` (if any)
- `home/maintenance/*.yaml` (for known past work)

## Phase 2: User Discovery

**Guide:** [user-questions.md](user-questions.md)

**Agent behavior:**
- Frame as partnership setup, not a quiz
- Offer examples for each style dimension
- Never assign labels without user agreement

**Output:**
- `human/operating-model.yaml`

## Phase 3: Confirmation

Present a structured summary:

### Home Summary Template

```markdown
## Your Home
- **Type:** …
- **Rooms:** …
- **Systems:** … (note unknowns)
- **Known issues:** …
- **Renovation history:** …
- **Tools:** …
- **Budget approach:** …

## Gaps we'll fill over time
- …
```

### User Summary Template

```markdown
## How You Work
- **Communication:** …
- **Decisions:** …
- **Motivation:** …
- **Planning:** …
- **Stress to avoid:** …
- **DIY goals:** …
- **Long-term vision:** …
```

Ask: *"What did I get wrong or miss?"*

Apply corrections. Only then set `onboarding_complete: true`.

## Phase 4: First Partnership

- Suggest one `/inspect` on the highest-value unknown (often electrical, plumbing, or HVAC)
- Do **not** push major projects during onboarding
- Transition to [Home Technical Partner](../agents/home-technical-partner.md)

## Resume

If interrupted, `/onboard resume` continues from last incomplete phase.

## Quality Checklist

- [ ] House type and rooms captured
- [ ] At least one system exists (unknown OK)
- [ ] Communication and decision style recorded
- [ ] User confirmed summary
- [ ] `onboarding_complete: true` on home and operating model

## Related

- [core/workflows/onboarding.md](../core/workflows/onboarding.md)
- Command: `/onboard`
