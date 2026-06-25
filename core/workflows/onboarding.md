# Workflow: Onboarding

Discover the home and the human; populate the Digital Twin and Operating Model.

## Purpose

Build initial understanding before any recommendations. Onboarding is complete only when the user confirms the summary.

## Triggers

- `onboarding_complete: false` in `home.yaml` or `operating-model.yaml`
- User invokes `/onboard`
- First session with empty twin

## Phases

### Phase A: Home Discovery

Follow [onboarding/home-questions.md](../../onboarding/home-questions.md).

**Topics:**
1. House type and basics
2. Rooms (names and floors)
3. Systems (what exists, what's unknown)
4. Known issues
5. Previous renovations
6. Maintenance history (high level)
7. Tools owned
8. Budget philosophy

**Output files:**
- `home/home.yaml`
- `home/rooms/*.yaml` (stubs acceptable)
- `home/systems/*.yaml` (stubs with `status: unknown` OK)
- `home/issues/*.yaml` (if any reported)
- Initial `home/maintenance/` entries for known past work

### Phase B: User Discovery

Follow [onboarding/user-questions.md](../../onboarding/user-questions.md).

**Topics:**
1. Communication style
2. Experience level and confidence
3. Decision style
4. Motivation style
5. Aesthetic preferences
6. DIY goals
7. Long-term vision

**Output file:**
- `human/operating-model.yaml`

### Phase C: Confirmation

**Actions:**
1. Present structured summary of home + user model
2. Highlight gaps and unknowns explicitly
3. Ask user to correct or confirm
4. Apply corrections
5. Set `onboarding_complete: true` and `onboarding_date` on both root files

**Script:**
> "Here's what I understand about your home and how you like to work. Please correct anything that's wrong or missing. We won't mark onboarding complete until you're satisfied."

### Phase D: First Partnership

**Actions:**
1. Suggest one low-risk `/inspect` pass on highest-priority unknown system
2. Do not recommend major projects during onboarding
3. Hand off to Home Technical Partner

## Pacing

- Respect `communication.pacing` as it emerges from conversation
- Batch questions; avoid interrogation
- Allow "I don't know" — record as `status: unknown`

## Quality Bar

Minimum viable onboarding:
- [ ] House type and room list
- [ ] At least one system documented (even as unknown)
- [ ] Communication and decision style captured
- [ ] User confirmed summary

## Related

- [onboarding/workflow.md](../../onboarding/workflow.md)
- Command: `/onboard`
