# GSD-antigravity

A port of the Get Shit Done (GSD) meta-prompting system for the Antigravity AI assistant.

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

## Usage

1. Copy the `.agent` folder to your project root.
2. Run `/gsd-map-codebase` if you have existing code.
3. Run `/gsd-new-project` to define your goals.
4. Run `/gsd-plan` to create a plan for your next task.
5. Run `/gsd-execute` to have Antigravity build it.
