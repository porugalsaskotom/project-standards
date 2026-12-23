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

When the user asks to create, start, initialize, or set up a new project based on Project Standards, follow the [Project creation workflow](project-setup/creation-workflow.md) before proposing project-specific architecture or creating project files. This is the mandatory entry point even when the user only says “create a project based on Project Standards”; do not require the user to remember or name the workflow.

The creation workflow then directs the agent to the [Project initialization and standard selection guide](project-setup/selection-guide.md). Treat Project Standards as the canonical baseline. Do not select a connected project as a default template or infer product requirements from its local rules. Inspect a connected project only when the user explicitly asks to reuse it.

- Follow the root [README](README.md) and the [Project creation workflow](project-setup/creation-workflow.md) when setting up a new project.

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
