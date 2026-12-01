# Project Pulse Agent Team

I will use GitHub Copilot CLI in a Codespace to orchestrate the custom agent team for Mona's Project Pulse dashboard. The agents work together in separate phases, with the Orchestrator coordinating handoffs and keeping each specialist within an explicit file scope.

## Orchestrator

- **Model:** Claude Opus 5.5
- **Responsibility:** Coordinates the Planner, Designer, and Coder; breaks the request into phases; delegates work; checks dependencies and overlapping file scopes; and verifies and reports the integrated result.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Model:** Claude Opus 5.5
- **Responsibility:** Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments and validation expectations.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Designer

- **Model:** Gemini 3.7 Flash
- **Responsibility:** Designs a polished, accessible, responsive Project Pulse dashboard with clear project cards, status badges, priority treatment, readable hierarchy, and deterministic CSS hooks.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)

## Coder

- **Model:** GPT-5.5
- **Responsibility:** Implements the dashboard code and support configuration within the assigned file scope, including runnable application setup when requested.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)

## How the team will build Project Pulse

1. The Orchestrator asks the Planner to research Project Pulse and produce a plan for `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`.
2. The Designer defines the dashboard structure and visual direction for the assigned HTML and CSS files, while respecting `.github/agents/` responsibilities and existing repository patterns.
3. The Coder implements the static app in the assigned files and creates the `Run Project Pulse Dashboard` launch configuration so the app opens `app/index.html`.
4. The Orchestrator verifies that the design, implementation, launch configuration, and app files work together, resolves blockers, and provides a final handoff for Mona's team.
