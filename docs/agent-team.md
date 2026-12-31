# Agent team

I will build Mona's Project Pulse dashboard with a coordinated custom-agent team orchestrated through GitHub Copilot CLI in a Codespace.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist team, breaks the dashboard work into phases, assigns file scopes, sequences dependent tasks, and verifies the integrated result. It delegates rather than implementing the code itself. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, and polished Project Pulse styling. It adds clear project cards, status badges, priority treatment, and consistent interaction patterns. | `.github/agents/designer.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the assigned dashboard code and supporting configuration, keeps behavior clear and testable, and validates the completed work. | `.github/agents/coder.agent.md` |
