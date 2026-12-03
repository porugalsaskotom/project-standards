# Project Standards

A shared baseline for creating, organizing, and developing projects with AI agents.

This repository is the central source of shared project standards. Projects that use it should keep local copies of the relevant instructions so agents can work reliably without fetching this repository during every task.

## Documents

- `AGENTS.md` - the main instructions for AI agents, including default behavior and how to apply Project Standards when creating a new project
- `project-workflow/communication.md` - how agents communicate and collaborate with the user
- `project-workflow/development.md` - the general workflow for inspecting, changing, testing, and verifying code
- `project-workflow/architecture.md` - module boundaries, extensibility, dependencies, data contracts, and compatibility
- `writing-rules/principles/typography.md` - default preferences for user-facing text: lowercase, paragraph-ending punctuation, and hyphens instead of long dashes
- `writing-rules/principles/interface-minimalism.md` - avoid redundant interface text and use context-aware labels

## Default principles

- Apply these standards by default whenever the user says to use or follow **Project Standards**
- The user communicates with agents in Russian by default
- Write project documentation, agent instructions, technical specifications, and code-facing documentation in English by default
- Prefer clear, precise, unambiguous, and actionable instructions; avoid contradictions and define requirements concretely
- Keep documentation concise but complete: include information that helps someone understand, use, or maintain the project, and avoid unnecessary detail
- Review documentation periodically and when the project changes; remove obsolete information, consolidate duplicates, and keep a clear source of truth
- User-facing text follows the typography principles unless the user explicitly requests another style or approves a project-specific exception
- Keep project-specific instructions focused on genuine project needs; do not copy irrelevant rules

## Using these standards in a new project

When a project is created according to Project Standards, add local copies of the relevant documents:

- `AGENTS.md` - tells agents to follow the local project instructions
- `PROJECT_WORKFLOW.md` - contains the relevant communication, development, and architecture standards from this repository
- `WRITING_RULES.md` - contains the applicable user-facing writing standards
- `README.md` - explains what the project does, how its files are organized, and how to set it up

Write these project documents in English by default. Local copies make the project's instructions available without requiring the central repository to be fetched during every task. When shared standards change, update local copies when relevant.

## Project-specific exceptions

Projects may add requirements that are specific to their architecture, stack, product, or audience. They should not silently override shared defaults. Document explicit exceptions in the project's local instructions.

## Connected projects

- [Daily Telegram Bot](https://github.com/porugalsaskotom/daily-telegram-bot)
- [Finally Normal Tests](https://github.com/porugalsaskotom/finally-normal-tests)

These projects were early examples of local agent instructions and writing rules. Their project-specific documentation should not automatically be treated as universal standards.
