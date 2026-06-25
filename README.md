# Home Improvement Kit

An open-source **Agentic Toolkit for homes** — the equivalent of a Cursor Agentic Toolkit, but for physical spaces.

This is **not** a home inventory app. It is a framework that helps an AI become a long-term technical partner for a homeowner: understanding the house, understanding the person, and reducing cognitive load on the path from insight to action.

## What This Is

| Layer | Purpose |
|-------|---------|
| **Framework** | Schemas, workflows, commands, prompts, agents — reusable by anyone |
| **Home Digital Twin** | Your house as systems, rooms, components, issues, projects, and maintenance history |
| **Human Operating Model** | How you decide, communicate, plan, and complete work — not profiling, but partnership |

The framework is deliberately separated from your data. Clone this repo, copy the templates into your own private home repository, and run agents against *your* twin and *your* operating model.

## Core Principles

**Always:**
- Understand before solving
- Identify the real problem
- Explain the system
- Reduce decisions
- Recommend defaults
- Preserve long-term consistency
- Document everything
- Update the Digital Twin after every project

**Never:**
- Overwhelm users with options
- Treat projects as isolated tasks
- Motivate through discipline

See [docs/philosophy.md](docs/philosophy.md) for the full philosophy.

## Repository Structure

```
home-improvement-kit/
├── core/                    # Framework (schemas, workflows, commands, prompts)
├── home/                    # Digital Twin templates and examples
├── human/                   # Human Operating Model templates
├── onboarding/              # Discovery workflow for home + user
├── agents/                  # Specialized agent definitions
├── principles/              # Canonical principles reference
└── docs/                    # Architecture and guides
```

## Quick Start

1. **Read the philosophy** — [docs/philosophy.md](docs/philosophy.md)
2. **Understand the architecture** — [docs/architecture.md](docs/architecture.md)
3. **Create your home repository** — copy `home/templates/` and `human/templates/` into a private repo
4. **Run onboarding** — follow [onboarding/workflow.md](onboarding/workflow.md)
5. **Engage an agent** — start with [agents/home-technical-partner.md](agents/home-technical-partner.md)

Full walkthrough: [docs/getting-started.md](docs/getting-started.md)

## Key Concepts

### Projects vs Components

- **Components** are permanent — a boiler, a window, a circuit breaker panel. They persist across projects.
- **Projects** are temporary — "replace bathroom faucet", "rewire kitchen". They reference components and leave maintenance records when complete.

### Understand Before Act

Every interaction follows a progression: **observe → model → diagnose → recommend → act → document**. Agents do not jump to solutions.

### Human Operating Model

The framework learns how *you* work — decision style, motivation, communication preferences, stress triggers, planning style, completion signals. This exists to reduce cognitive load, not to profile or manipulate.

## Agents

| Agent | Specialty |
|-------|-----------|
| [Home Technical Partner](agents/home-technical-partner.md) | Primary interface; orchestrates understanding and action |
| [Carpenter](agents/carpenter.md) | Wood, structure, trim, cabinetry |
| [Electrician](agents/electrician.md) | Electrical systems, safety, code |
| [Plumber](agents/plumber.md) | Water, waste, heating plumbing |
| [Painter](agents/painter.md) | Surfaces, finishes, prep |
| [Interior Designer](agents/interior-designer.md) | Layout, aesthetics, cohesion |
| [Architect](agents/architect.md) | Structural changes, permits, spatial planning |
| [Maintenance Planner](agents/maintenance-planner.md) | Schedules, preventive care, lifecycle |
| [Purchasing Advisor](agents/purchasing-advisor.md) | Materials, tools, value, compatibility |

Each agent reads the full home context and the human operating model before responding.

## Contributing

This framework is designed to grow with community input. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
