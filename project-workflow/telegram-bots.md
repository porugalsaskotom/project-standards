# Telegram bot development

Use this guidance only for projects that receive or send Telegram Bot API updates. It supplements [Architecture and data design](architecture.md); it does not restate general module-boundary, language, copy, or Git rules.

For the default GitHub + Cloudflare Workers infrastructure, follow [Telegram bot deployment on Cloudflare Workers](telegram-bot-cloudflare.md), the [logging and diagnosis standard](telegram-bot-logging.md), and its [owner-facing setup guide](../project-setup/telegram-bot-cloudflare-setup.md). Do not invent a separate deployment or webhook-registration workflow when the shared default already applies.

## Update processing

- Validate the webhook secret before processing a request. Validate update shape and enforce the project's chat, user, or role access rules before applying actions.
- Treat Telegram delivery as retryable. Use `update_id` to distinguish updates and prevent a repeated delivery from applying the same state change again.
- Claim or otherwise serialize an update before applying business side effects. A duplicate already completed update should not be processed again; an update currently being processed should receive a retryable response when appropriate.
- On failure, leave a clear retry path. Use an expiring processing lease or an equivalent recovery mechanism so an interrupted update cannot stay locked forever.
- Do not promise exactly-once behavior across Telegram API calls and storage writes: they are not one transaction. Make effects idempotent where practical and document the remaining replay window.
- When webhooks, scheduled jobs, or other entry points can change the same state, coordinate them through an atomic storage mechanism. Expired lock owners must not overwrite a newer owner's data.

## Conversational flows

- For a bot with multi-step input, represent the active flow explicitly and keep its temporary values scoped to that flow.
- Navigation to a different command, screen, or task should cancel the previous flow and clear its temporary values so the next message cannot be consumed by a stale prompt.
- Invalid input should keep the flow active and repeat a useful prompt. Successful completion should clear temporary flow state before showing the destination.
- A back action should return to the correct context for the active flow. Keep this rule only when the bot offers back navigation or equivalent cancellation controls.

For visual labels and keyboard layout, also follow [Telegram bot interface and inline-button style](telegram-bot-interface.md). Keep these presentation rules separate from callback identifiers and authorization logic.

## Inline buttons and callback queries

- Treat callback identifiers and payload formats as an internal API between rendered keyboards and update handlers. Inspect both producers and consumers before changing them.
- Validate callback data and the update's authorization context before changing state; do not treat a button payload as proof that the user may perform an action.
- Acknowledge callback queries promptly so Telegram can stop showing the pending-action indicator. Keep the acknowledgement separate from the business result shown to the user.

## Project-specific choices

Telegram does not require one database, locking strategy, flow-state schema, or module layout. Choose these from the project's concurrency and recovery needs, then document the actual contract locally. Follow the shared architecture standard for boundaries and the shared writing standards for user-facing language and copy.
