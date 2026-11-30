# Project Standards

A shared baseline for creating, organizing, and developing projects with AI agents.

This repository is the central source of shared project standards. Projects that use it should keep local copies of the relevant instructions so agents can work reliably without fetching this repository during every task.

## Documents

- `AGENTS.md` - the main instructions for AI agents, including default behavior and how to apply Project Standards when creating a new project
- `project-workflow/communication.md` - how agents communicate and collaborate with the user
- `project-workflow/development.md` - the general workflow for inspecting, changing, and verifying code
- `writing-rules/principles/typography.md` - default preferences for user-facing text: lowercase, paragraph-ending punctuation, and hyphens instead of long dashes

## Default principles

- Apply these standards by default whenever the user says to use or follow **Project Standards**
- The user communicates with agents in Russian by default
- Technical and developer-facing documentation is written in English by default
- User-facing text follows the typography principles unless the user explicitly requests another style or approves a project-specific exception
- Keep project-specific instructions focused on genuine project needs; do not copy irrelevant rules

## Using these standards in a new project

When a project is created according to Project Standards, add local copies of the relevant documents:

- `AGENTS.md` - tells agents to follow the local project instructions
- `PROJECT_WORKFLOW.md` - contains the relevant communication and development workflow rules
- `WRITING_RULES.md` - contains the applicable user-facing writing rules
- `README.md` - explains what the project does, how its files are organized, and how to set it up

Local copies make the project's instructions available without requiring a live connection to this repository for every task. When shared standards change, update local copies when relevant.

## Project-specific exceptions

Projects may add requirements that are specific to their architecture, stack, product, or audience. They should not silently override shared defaults. Document explicit exceptions in the project's local instructions.

## Connected projects

- [Daily Telegram Bot](https://github.com/porugalsaskotom/daily-telegram-bot)
- [Finally Normal Tests](https://github.com/porugalsaskotom/finally-normal-tests)

These projects were early examples of local agent instructions and writing rules. Their project-specific documentation should not automatically be treated as universal standards.
