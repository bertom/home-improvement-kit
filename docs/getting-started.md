# Getting Started

This guide walks you from zero to a working Home Improvement Kit setup with your own Digital Twin and Human Operating Model.

## Prerequisites

- A way to run an AI agent with file context (Cursor, Claude Code, custom setup)
- A private repository or directory for your home data
- 30–60 minutes for initial onboarding

## Step 1: Clone the Framework

```bash
git clone https://github.com/bertom/home-improvement-kit.git
```

Or add it as a submodule in your private home repository:

```bash
git submodule add https://github.com/bertom/home-improvement-kit.git framework
```

## Step 2: Create Your Home Repository

```bash
mkdir my-home && cd my-home
git init

# Copy templates
cp -r /path/to/home-improvement-kit/home/templates/* home/
cp -r /path/to/home-improvement-kit/human/templates/* human/
```

Your structure should look like:

```
my-home/
├── home/
│   ├── home.yaml
│   ├── systems/
│   ├── rooms/
│   ├── components/
│   ├── issues/
│   ├── projects/
│   └── maintenance/
└── human/
    └── operating-model.yaml
```

## Step 3: Configure Your AI Context

Point your agent at:

1. **Framework** — `home-improvement-kit/` (principles, agents, commands)
2. **Your data** — `my-home/home/` and `my-home/human/`

In Cursor, add both directories to your workspace or reference them in rules:

```
When helping with home improvement, follow the Home Improvement Kit framework.
Read principles/principles.md and agents/home-technical-partner.md first.
Use home/ and human/ as the source of truth for this household.
```

## Step 4: Run Onboarding

Invoke the onboarding workflow:

```
/onboard
```

Or manually ask your agent:

> "Let's onboard my home using the Home Improvement Kit onboarding workflow. Start with the home discovery phase."

Follow [onboarding/workflow.md](../onboarding/workflow.md). The agent will:

1. Discover home structure (type, rooms, systems, issues, history)
2. Discover user preferences (communication, decisions, goals)
3. Write populated YAML files to your twin and operating model
4. Summarize understanding and confirm before marking onboarding complete

**Do not skip confirmation.** Onboarding ends only when you validate the summary.

## Step 5: Engage the Home Technical Partner

After onboarding, your default agent is the [Home Technical Partner](../agents/home-technical-partner.md).

Example prompts:

- "The guest bathroom tap drips after I turn it off. Help me understand what's going on."
- "I want to add recessed lighting in the living room. What should I know first?"
- "What maintenance am I overdue on?"

The agent should **understand first**, then recommend a single default path.

## Step 6: Maintain the Twin

After every project or significant discovery:

```
/update-twin
```

Or:

> "We finished replacing the faucet. Update the digital twin."

Maintenance records are append-only. Projects archive when complete. Issues resolve with linked records.

## Common Commands

| Command | When to use |
|---------|-------------|
| `/inspect kitchen` | Learn what's known about a room |
| `/diagnose dripping-tap` | Root-cause an issue |
| `/plan-project paint hallway` | Scope a new project |
| `/recommend water-heater` | Get a default recommendation |
| `/maintain` | Review preventive maintenance |

See [core/commands/](../core/commands/) for full command definitions.

## Invoking Specialists

Ask explicitly or let the Technical Partner route:

> "I need an electrician's perspective on whether my panel can handle an EV charger."

The specialist agent reads the same twin and operating model, applies trade-specific knowledge, and returns to the orchestrator pattern for twin updates.

## Tips

1. **Start incomplete.** A partial twin is fine. The framework expects discovery over time.
2. **One issue at a time.** Depth beats breadth early on.
3. **Correct the model.** If the AI misunderstands your decision style, update `human/operating-model.yaml`.
4. **Archive, don't delete.** Completed projects and resolved issues stay in history.

## Next Steps

- Read [separation-of-concerns.md](separation-of-concerns.md) for boundary rules
- Review [core/workflows/](../core/workflows/) for process details
- Explore [agents/](../agents/) for specialist capabilities
