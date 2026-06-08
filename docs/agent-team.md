# Agent team

This project uses a custom agent team defined under `.github/agents` and orchestrated through GitHub Copilot CLI in a Codespace.

- **Orchestrator**
  - Model: `Claude Opus 4.7 (copilot)`
  - Responsibility: Coordinates the overall workflow, breaks the dashboard request into tasks, delegates work to the Planner, Coder, and Designer, and ensures the final result integrates cleanly.
  - Definition: `.github/agents/orchestrator.agent.md`

- **Planner**
  - Model: `Claude Opus 4.7 (copilot)`
  - Responsibility: Researches the repo, crafts the implementation plan, identifies dependencies and validation steps, and produces a practical task breakdown for the team.
  - Definition: `.github/agents/planner.agent.md`

- **Coder**
  - Model: `GPT-5.5 (copilot)`
  - Responsibility: Implements the dashboard code, fixes bugs, writes support configuration when needed, and follows repository patterns with clear, testable behavior.
  - Definition: `.github/agents/coder.agent.md`

- **Designer**
  - Model: `Gemini 3.1 Pro (copilot)`
  - Responsibility: Creates the Project Pulse dashboard UI/UX, responsive layout, accessibility, and styling guidance to make the frontend polished and user-friendly.
  - Definition: `.github/agents/designer.agent.md`

> Note: This work is being orchestrated using GitHub Copilot CLI in a Codespace, with the Orchestrator driving the agent collaboration.