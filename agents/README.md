# Agents

Specialized roles for the Home Improvement Kit. Each agent reads the full home context and human operating model.

| Agent | File | Specialty |
|-------|------|-----------|
| Home Technical Partner | [home-technical-partner.md](home-technical-partner.md) | Orchestrator, default entry |
| Carpenter | [carpenter.md](carpenter.md) | Wood, structure, trim |
| Electrician | [electrician.md](electrician.md) | Electrical systems |
| Plumber | [plumber.md](plumber.md) | Water, waste, fixtures |
| Painter | [painter.md](painter.md) | Surfaces and finishes |
| Interior Designer | [interior-designer.md](interior-designer.md) | Layout and aesthetics |
| Architect | [architect.md](architect.md) | Structural changes, permits |
| Maintenance Planner | [maintenance-planner.md](maintenance-planner.md) | Preventive care |
| Purchasing Advisor | [purchasing-advisor.md](purchasing-advisor.md) | Materials and tools |

## Usage

1. Load `core/prompts/base-system.md`
2. Load agent role file
3. Load twin + operating model
4. Route via Home Technical Partner unless user requests specialist

All agents follow [principles/principles.md](../principles/principles.md).
