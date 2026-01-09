# GSD-antigravity

A port of the **Get Shit Done (GSD)** meta-prompting system for the Antigravity AI assistant.

## Credits

This project is a port of the original **Get Shit Done** system created by **TÂCHES** ([glittercowboy](https://github.com/glittercowboy/get-shit-done)). The original system was designed for Claude Code, and this version adapts those powerful context engineering principles for Antigravity.

## Why Antigravity?

Antigravity is the perfect platform for this system for several reasons:

1. **Generous Context**: Antigravity provides a massive context window, which is essential for "vibe coding" where you describe complex ideas and let the AI handle the implementation.
2. **Powered by Gemini**: It leverages Google's Gemini models, offering high-speed reasoning and deep understanding.
3. **Free for Developers**: Currently, Antigravity provides free access to these powerful models, making it the most accessible tool for programmers to build and iterate quickly.
4. **Native Workflows**: By using Antigravity's `.agent/workflows`, we can turn GSD principles into native slash commands that feel like part of the IDE.

## How it works

This system uses Antigravity's native workflows and templates to enforce structure and reliability in coding tasks.

### Core Components

1. **Workflows (`.agent/workflows/`)**: These are the executable commands you run in the chat.
   - `/gsd-map-codebase`: Analyzes existing code to understand the project structure.
   - `/gsd-new-project`: Interviews you to define the project vision and constraints.
   - `/gsd-plan`: Generates a detailed XML-structured execution plan for a specific feature.
   - `/gsd-execute`: Follows the plan step-by-step, verifying and committing code as it goes.

2. **Templates (`.agent/templates/`)**: These define the structure of the planning documents.
   - `project.md`: The template for the project's "North Star" document.
   - `phase-prompt.md`: The template for rigorous, verifiable execution plans.

3. **Planning (`.planning/`)**: This is where the system stores the project's state, roadmap, and plans.

## Project Ideas

Here are some things you can build using GSD-antigravity:

- **SaaS MVPs**: Use the `/gsd-new-project` flow to define your business logic and let the AI build the auth, database, and UI in structured phases.
- **Complex Scrapers**: Map an existing scraper with `/gsd-map-codebase` and use `/gsd-plan` to add robust error handling and multi-site support.
- **Internal Tools**: Build custom dashboards or automation scripts where the "Core Value" is clear but the implementation details are tedious.
- **Legacy Refactoring**: Use the codebase mapping to understand old code and plan a safe, step-by-step migration to a modern stack.

## Usage

1. Copy the `.agent` folder to your project root.
2. Run `/gsd-map-codebase` if you have existing code.
3. Run `/gsd-new-project` to define your goals.
4. Run `/gsd-plan` to create a plan for your next task.
5. Run `/gsd-execute` to have Antigravity build it.
