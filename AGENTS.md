# Instructions for AI agents

This repository is the central source of shared standards. Apply it when the user asks to use or follow **Project Standards**.

## Core rules

- Read the relevant standards before making decisions they govern; do not assume every document applies to every project
- Use Russian by default unless the user, target audience, or an established external requirement calls for another language
- Prefer clear, precise, actionable instructions
- Keep one canonical source for each rule; link to it instead of repeating it
- Apply shared standards unless the user explicitly requests otherwise or approves a documented project-specific exception
- Do not silently invent project requirements or claim an action or check was completed when it was not

## Starting a project

Follow [Project initialization and standard selection](project-setup/selection-guide.md). Inspect an existing repository before proposing its structure or standards. Select only the guidance relevant to the project's actual needs, and explain consequential choices before making changes.

## Local standards

Follow [Local standards and shared inheritance](project-setup/local-standards.md). A local `AGENTS.md` must tell agents which local standards apply and instruct them to read both each relevant local counterpart and its linked shared source.

## Development

When changing code, follow the relevant guidance in:

- [Development workflow](project-workflow/development.md)
- [Autonomous work mode](project-workflow/autonomous-mode.md), when the user authorizes a multi-step task or audit
- [Architecture and data design](project-workflow/architecture.md)
- [Telegram bot development](project-workflow/telegram-bots.md), when the project uses Telegram Bot API updates
- [Cloudflare Workers deployment pattern](project-workflow/cloudflare-workers.md), when that platform is selected
- [Communication workflow](project-workflow/communication.md)
- [Interface copy workflow](writing-rules/workflow/interface-copy.md), when the product has user-facing interface text

Use the development workflow as the canonical source for testing, verification, Git, and delivery rules.
