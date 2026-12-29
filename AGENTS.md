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

The creation workflow then directs the agent to the [Project initialization and standard selection guide](project-setup/selection-guide.md). Read the root [README](README.md) for the standards index and current scope. Treat Project Standards as the canonical baseline. Do not select a connected project as a default template or infer product requirements from its local rules. Inspect a connected project only when the user explicitly asks to reuse it.

## Local standards

Follow [Local standards and shared inheritance](project-setup/local-standards.md). A local `AGENTS.md` must tell agents which local standards apply and instruct them to read both each relevant local counterpart and its linked shared source.

## Development

When changing code, follow the relevant guidance in:

- [Development workflow](project-workflow/development.md)
- [Diagnostics and troubleshooting](project-workflow/diagnostics-and-troubleshooting.md), whenever investigating a defect, debugging unexpected behavior, or repairing an existing implementation
- [Autonomous work mode](project-workflow/autonomous-mode.md), when the user authorizes a multi-step task or audit
- [Architecture and data design](project-workflow/architecture.md)
- [Telegram bot development](project-workflow/telegram-bots.md), when the project uses Telegram Bot API updates
- [Telegram bot interface and inline-button style](project-workflow/telegram-bot-interface.md), whenever creating, adding, removing, or changing any Telegram button, inline keyboard, navigation control, or interaction label. This is mandatory even when the user only asks for a button change and does not mention Project Standards.
- [Cloudflare Workers deployment pattern](project-workflow/cloudflare-workers.md), when that platform is selected
- [Telegram bot infrastructure procedure](project-workflow/telegram-bot-cloudflare.md), when setting up or operating a Telegram bot on Cloudflare
- [Telegram bot logging and diagnosis](project-workflow/telegram-bot-logging.md), whenever operating or diagnosing a Telegram bot on Cloudflare
- [Telegram bot setup guide for the project owner](project-setup/telegram-bot-cloudflare-setup.md), when guiding the user through GitHub/Cloudflare/Telegram setup
- [Communication workflow](project-workflow/communication.md)
- [Interface copy workflow](writing-rules/workflow/interface-copy.md), when the product has user-facing interface text

Use the development workflow as the canonical source for testing, verification, Git, and delivery rules.
