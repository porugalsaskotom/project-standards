# Project Standards

A shared, adaptable baseline for creating, organizing, and developing projects with AI agents.

This repository is a source of guidance, not a template to copy in full. Select standards according to each project's purpose, audience, structure, and technical needs.

## Getting started

When the user asks to use Project Standards, read `AGENTS.md`, inspect the project repository if available, and follow the [project initialization guide](project-setup/selection-guide.md). Apply only relevant standards and keep local instructions focused on project-specific needs.

## Documents

### Setup

- `AGENTS.md` - entry point for AI agents
- [Project initialization and standard selection](project-setup/selection-guide.md) - understand a project and choose applicable standards
- [Local standards and shared inheritance](project-setup/local-standards.md) - extend shared guidance without copying it

### Project workflow

- [Communication](project-workflow/communication.md) - working with the user
- [Development](project-workflow/development.md) - code changes, documentation, tests and verification, Git workflow, and delivery
- [Autonomous work mode](project-workflow/autonomous-mode.md) - how to continue authorized multi-step work, decide when to act, and when to ask
- [Architecture and data design](project-workflow/architecture.md) - module boundaries, extensibility, dependencies, and data compatibility
- [Telegram bot development](project-workflow/telegram-bots.md) - Telegram update delivery, callback queries, and conversational flow state
- [Cloudflare Workers deployment pattern](project-workflow/cloudflare-workers.md) - optional GitHub-to-Cloudflare deployment and resource guidance

### Writing rules

- [Typography](writing-rules/principles/typography.md) - language, letter case, punctuation, and dashes
- [Contextual minimalism](writing-rules/principles/interface-minimalism.md) - concise, context-aware interface text
- [Interface copy workflow](writing-rules/workflow/interface-copy.md) - organizing and maintaining user-facing strings

## Shared principles

- Keep instructions clear, actionable, and concise
- Maintain one canonical source for each rule
- Use Russian by default unless the user or intended audience requires another language
- Apply project-specific exceptions only when they are explicit and authorized
- Do not impose standards, abstractions, or files that do not help the project

## Connected projects

- [Daily Telegram Bot](https://github.com/porugalsaskotom/daily-telegram-bot)
- [Finally Normal Tests](https://github.com/porugalsaskotom/finally-normal-tests)

These are examples of projects that have used local instructions. Their project-specific rules are not automatically universal standards.
