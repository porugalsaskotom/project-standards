# Project Standards

A shared, adaptable baseline for creating, organizing, and developing projects with AI agents.

This repository is a source of guidance, not a template to copy in full. Select standards according to each project's purpose, audience, structure, and technical needs.

## Getting started

When the user asks to create, start, initialize, or set up a new project using Project Standards, first follow the mandatory [project creation workflow](project-setup/creation-workflow.md). The workflow routes the agent through project understanding, standard selection, agreement, and initialization. The user does not need to name the workflow.

## Documents

### Setup

- `AGENTS.md` - entry point for AI agents
- [Project creation workflow](project-setup/creation-workflow.md) - mandatory entry for every new project based on Project Standards
- [Project initialization and standard selection](project-setup/selection-guide.md) - understand a project and choose applicable standards
- [Local standards and shared inheritance](project-setup/local-standards.md) - extend shared guidance without copying it

### Project workflow

- [Communication](project-workflow/communication.md) - working with the user
- [Development](project-workflow/development.md) - code changes, documentation, tests and verification, Git workflow, and delivery
- [Diagnostics and troubleshooting](project-workflow/diagnostics-and-troubleshooting.md) - evidence-based debugging, root-cause analysis, safe repairs, verification, and direct links for user actions
- [Autonomous work mode](project-workflow/autonomous-mode.md) - how to continue authorized multi-step work, decide when to act, and when to ask
- [Architecture and data design](project-workflow/architecture.md) - module boundaries, extensibility, dependencies, and data compatibility
- [Telegram bot development](project-workflow/telegram-bots.md) - Telegram update delivery, callback queries, and conversational flow state
- [Telegram bot interface and inline-button style](project-workflow/telegram-bot-interface.md) - compact labels, action icons, add/edit/back controls, and confirmations
- [Cloudflare Workers deployment pattern](project-workflow/cloudflare-workers.md) - GitHub-to-Cloudflare deployment and resource guidance
- [Telegram bot infrastructure procedure](project-workflow/telegram-bot-cloudflare.md) - default architecture and agent operating procedure for Telegram bots
- [Telegram bot logging and diagnosis](project-workflow/telegram-bot-logging.md) - default persistent Cloudflare logs and agent-led troubleshooting without owner-run diagnostic commands
- [Telegram bot setup guide](project-setup/telegram-bot-cloudflare-setup.md) - owner-facing setup of GitHub access, Cloudflare Builds, secrets, webhook, and D1 migrations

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

These are examples of projects that have used local instructions, not default project templates. Their product, architecture, and implementation decisions do not become requirements for another project unless the user explicitly asks to reuse them. Project Standards itself is the canonical baseline.
