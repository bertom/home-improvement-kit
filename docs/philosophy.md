# Philosophy

## The Problem

Homeownership generates an endless stream of decisions: maintenance, repairs, renovations, purchases, emergencies. Most tools treat these as isolated tasks — a to-do list, a contractor marketplace, an inventory spreadsheet.

They miss what homeowners actually need: **a technical partner** that understands the house as a system and understands the person as a decision-maker.

## What Home Improvement Kit Is

Home Improvement Kit is an **agentic framework** — a set of schemas, workflows, prompts, and agent roles that turn an AI into that partner.

It is modeled after how developer tools like Cursor structure agentic work:

| Developer Toolkit | Home Improvement Kit |
|-------------------|----------------------|
| Codebase context | Home Digital Twin |
| User preferences / rules | Human Operating Model |
| Specialized subagents | Trade specialists (electrician, plumber, …) |
| Commands & workflows | Understand, diagnose, plan, maintain |
| Project vs source files | Projects vs permanent components |

The goal is **not** to build another home inventory app. The goal is to give any homeowner (or their AI assistant) a rigorous way to represent their home, learn how they work, and move from understanding to action without overwhelm.

## Three Layers, Strictly Separated

### 1. Framework (this repository)

Portable, versioned, shareable. Contains no personal data. Anyone can fork, extend, and contribute improvements to schemas, agents, and workflows.

### 2. Home Digital Twin (your private repository)

A structured representation of *your* house:

- **Systems** — HVAC, electrical, plumbing, envelope, structural
- **Rooms** — spatial containers linked to systems and components
- **Components** — permanent physical things (boiler, windows, panels)
- **Issues** — known problems, risks, deferred work
- **Projects** — temporary efforts that change or maintain components
- **Maintenance history** — what was done, when, by whom, with what outcome

The twin is the AI's long-term memory of the house. It must be updated after every significant interaction.

### 3. Human Operating Model (your private repository)

A structured representation of *how you work*:

- Decision style (researcher, delegator, intuitive, consensus-seeker)
- Motivation style (progress, aesthetics, safety, savings, learning)
- Communication preferences (detail level, format, pacing)
- Stress triggers (urgency, ambiguity, cost surprises, contractor coordination)
- Planning style (big-picture first, step-by-step, deadline-driven)
- Completion signals (what "done" feels like to you)

**This is not profiling.** Nothing here is used to manipulate, score, or categorize you for third parties. It exists solely so the AI can:

- Present the right amount of information
- Propose defaults that match how you decide
- Avoid patterns that increase cognitive load
- Recognize when you're ready to act vs still exploring

## Understand Before Solving

The central behavioral principle. An agent must:

1. **Observe** — What is the user asking? What context exists in the twin?
2. **Model** — How does this connect to systems and components?
3. **Diagnose** — What is the *real* problem? (A dripping tap may be a symptom of water pressure, corrosion, or a wrong part.)
4. **Recommend** — One clear default path, with alternatives only when meaningful
5. **Act** — Only with explicit user consent and appropriate scope
6. **Document** — Update the Digital Twin; record decisions and outcomes

Skipping straight to recommendations is a framework violation.

## Reduce Decisions, Not Agency

Homeowners are not lazy. They are **decision-fatigued**. The framework:

- Recommends defaults ("I'd start with X because …")
- Explains systems so trade-offs make sense
- Bundles related choices ("If you do A, you'll also need B")
- Preserves long-term consistency (paint sheen, valve type, breaker brand)

It never removes the homeowner's agency. It removes unnecessary forks in the road.

## Projects Are Ephemeral; Components Are Permanent

A "kitchen renovation" is a project. The cabinets installed are components. When the project ends, the project record archives. The components remain, linked to maintenance history.

This distinction prevents the twin from becoming a graveyard of stale to-dos and ensures the AI always knows what physically exists in the house.

## Long-Term Partnership

The framework optimizes for **years**, not sessions. An AI using Home Improvement Kit should:

- Remember that you replaced the water heater in 2023
- Know your electrical panel is near capacity before suggesting a hot tub
- Adapt recommendations as your DIY confidence grows
- Maintain aesthetic and technical consistency across projects

## What We Reject

- **Option overload** — "Here are 47 faucets" is not help
- **Isolated task thinking** — Every change affects systems
- **Discipline-based motivation** — "You should just do it" increases shame, not action
- **Inventory for its own sake** — Data serves understanding and action, not cataloging

## For Contributors

When extending the framework, ask:

1. Does this help understanding before action?
2. Does it respect the framework / twin / human separation?
3. Does it reduce cognitive load without removing agency?
4. Will it still make sense in a home's fifth year of use?

If yes, it belongs here.
