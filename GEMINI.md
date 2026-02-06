# Superpowers Project Context

## Project Overview
**Superpowers** is a comprehensive software development workflow engine designed for AI coding agents (Claude Code, Codex, OpenCode). It transforms the agent from a reactive code generator into a proactive engineer by enforcing structured workflows, test-driven development (TDD), and systematic debugging.

The core philosophy emphasizes:
- **Test-Driven Development:** Write tests first, always (Red-Green-Refactor).
- **Systematic Process:** Process over guessing.
- **Complexity Reduction:** Simplicity, YAGNI, and DRY.
- **Evidence over Claims:** Verification before declaring success.

## Core Workflows
The system enforces a strict lifecycle for engineering tasks:

1.  **Brainstorming** (`brainstorming`): Activates before code. Refines ideas, explores alternatives, and produces a validated design.
2.  **Setup** (`using-git-worktrees`): Creates isolated git worktrees and ensures a clean test baseline.
3.  **Planning** (`writing-plans`): Breaks work into atomic (2-5 minute) tasks with exact file paths and verification steps.
4.  **Execution** (`subagent-driven-development` or `executing-plans`):
    *   Dispatches sub-agents for each task.
    *   Enforces a two-stage review: **Spec Compliance** (did we build the right thing?) and **Code Quality** (did we build it right?).
5.  **Implementation** (`test-driven-development`): Enforces the Red-Green-Refactor cycle.
6.  **Review** (`requesting-code-review`): Pre-review checklist before human handoff.
7.  **Completion** (`finishing-a-development-branch`): Merge/PR decision workflow and cleanup.

## Directory Structure
The project is centered around the `.gemini/` directory (simulating the plugin structure):

*   **`.gemini/agents/`**: Definitions for autonomous agents (e.g., `code-reviewer.md`) using Markdown with YAML frontmatter.
*   **`.gemini/commands/`**: Slash command definitions (e.g., `brainstorm.md`, `execute-plan.md`) mapping to skills.
*   **`.gemini/docs/`**: Documentation for different platforms (Codex, OpenCode) and specific guides (Testing).
*   **`.gemini/hooks/`**: Event hooks (e.g., `session-start.sh`) that trigger skills or setup environments automatically.
*   **`.gemini/lib/`**: Core shared JavaScript libraries (e.g., `skills-core.js`) for skill discovery and parsing.
*   **`.gemini/skills/`**: The heart of the system. Each subdirectory contains a `SKILL.md` defining a capability (e.g., `agent-development`, `systematic-debugging`).
*   **`.gemini/tests/`** & **`tests/`**: Test suites for validating skills and agent behaviors.

## Key Files
*   **`.gemini/README.md`**: Main entry point explaining the philosophy and installation.
*   **`.gemini/settings.json`**: Configuration for MCP servers (Zotero, Prompts.chat, NotebookLM).
*   **`.gemini/lib/skills-core.js`**: Core logic for finding, parsing, and resolving skills (ES Module).
*   **`.gemini/RELEASE-NOTES.md`**: Detailed changelog of the project.

## Development & Contribution
*   **Skill Creation**: Follow the `writing-skills` guide. New skills live in `.gemini/skills/`.
*   **Testing**:
    *   `tests/skill-triggering/`: Validates skills trigger from natural language prompts.
    *   `tests/claude-code/`: Integration tests using headless Claude.
    *   `tests/subagent-driven-dev/`: End-to-end workflow validation (e.g., Go Fractals, Svelte Todo).
*   **Contribution Flow**: Fork repository -> Create branch -> Add/Edit Skill -> Test -> Submit PR.

## Installation
The system is designed to be installed as a plugin:
*   **Claude Code**: Via `/plugin install superpowers@superpowers-marketplace`.
*   **Codex/OpenCode**: Manual setup or via `superpowers-codex` script/plugin.

## Technologies
*   **Core**: Markdown (Agents/Skills), Shell Scripts (Hooks), JavaScript (Lib/Tests).
*   **Testing**: Python (`analyze-token-usage.py`), Playwright (Web App Testing), Node.js.
*   **MCP**: Integrates with Model Context Protocol servers for extended capabilities.
