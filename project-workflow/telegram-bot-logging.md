# Telegram bot logging and diagnosis on Cloudflare Workers

This standard applies by default to Telegram bots deployed on Cloudflare Workers. It is part of the shared [Telegram bot deployment standard](telegram-bot-cloudflare.md).

The goal is simple: the bot records enough operational history automatically for an agent to investigate a reported failure without asking the owner to run a diagnostic command or enable logging after the failure.

## Default behavior

- Enable Cloudflare Workers observability logs for every Telegram bot Worker.
- Enable invocation/request logs and persistent log storage using the Cloudflare logging settings available to the project.
- Keep logging enabled during normal operation. Do not turn it on only after a failure is reported.
- **Keep observability configuration in the repository's `wrangler.toml`** so it survives subsequent Wrangler deployments. Do not rely only on settings toggled manually in the Cloudflare Dashboard or changed through a one-off API call.
- Configure the applicable `[observability]`, `[observability.logs]`, and, when relevant, `[observability.traces]` sections in Wrangler. Enable logs, persistence, and invocation logs as supported by the project's Wrangler version and Cloudflare plan. Do not copy unsupported options blindly; check the current Wrangler schema when necessary.
- After any change to Wrangler configuration or deployment, verify in Cloudflare that the intended Observability settings remain enabled. A successful deploy alone does not prove that logging configuration persisted.
- Use Cloudflare's native Workers Logs as the default log store. Do not create a D1 table, KV namespace, R2 bucket, external logging service, or scheduled cleanup job just for ordinary bot logs.
- Use the retention and ingestion limits of the project's Cloudflare plan. Do not promise a fixed retention period or price in project documentation; check current Cloudflare plan details when needed.
- Verify that a real Telegram update produces searchable log events after initial setup.
- For an existing bot, do not assume that enabling Cloudflare invocation logs creates application-level stage events. Inspect the source and add the minimal structured start/completion/error events when adopting this standard.

## What to record

Use concise structured log events. For each incoming Telegram update, record:

1. Update received / processing started
2. Processing completed, including outcome and elapsed time where practical
3. Processing failed, including the original error and stack trace where available

Include only useful, non-sensitive context, such as:

- event name and processing stage
- Telegram update ID
- update type (for example, message or callback query)
- command name or safe action identifier, when available
- Worker/script version or deployment identifier when available
- elapsed time and outcome

The start event without a corresponding completion event is useful evidence of where processing stopped. Record callback-query handling in the same way as message-command handling.

## What not to record

- Bot tokens, webhook secrets, API keys, passwords, authorization headers, or credential-bearing URLs
- Full Telegram update payloads or complete message text
- Unnecessary personal data, chat contents, or user identifiers
- Large request/response bodies or routine details that do not help diagnose failures

Do not log every internal function call or every successful database query. Prefer one start event and one completion event per incoming update, plus relevant warnings and errors. Logging must remain lightweight.

Logging must not become a new failure point: a logging failure should not prevent normal bot processing where practical. Preserve the original application error rather than replacing it with a logging error.

## Agent diagnosis workflow

When the owner reports that a Telegram bot on Cloudflare is stuck, unresponsive, or behaving unexpectedly:

1. Inspect the Cloudflare Worker logs first. Do not ask the owner to send a special Telegram command or enable logs if the shared default has been applied.
2. Select the affected Worker and a time window around the reported problem.
3. Inspect the latest update start/completion/error events and compare them by update ID.
4. Check invocation outcome/status, timestamps, and the deployed Worker version. Compare the deployed version with the repository's current commit when relevant.
5. Trace the last completed stage and the first missing or failed stage. Check related D1 records or other runtime state only when the logs point to them.
6. Report what the evidence establishes, what remains uncertain, and the smallest next diagnostic or repair step.

If no useful logs are available, verify the Worker logging configuration and whether the relevant request reached the Worker. Check both the source-controlled Wrangler configuration and the effective Cloudflare settings; do not assume that a Dashboard toggle survived a later deploy. Explain the evidence gap; do not pretend that the failure was diagnosed.

Do not change production data, clear locks, replay updates, reset state, or modify logging retention as part of diagnosis unless the user has authorized that action.

## Project owner setup and ongoing operation

During initial Cloudflare setup, enable persistent Workers invocation logs and verify that events appear after a test Telegram interaction. Keep the settings enabled for normal operation and represented in Wrangler configuration.

The owner does not need to run a diagnostic command when something goes wrong. They only need to tell the agent which bot is affected and approximately when the issue occurred. The agent should inspect the existing Cloudflare logs directly when the connected Cloudflare account provides access.

## Scope and exceptions

This default applies to Telegram bots running on Cloudflare Workers. It does not automatically apply to bots hosted elsewhere or to non-Telegram projects.

Use a different logging provider or persistent application-level diagnostic store only when Cloudflare's native logs are unavailable or a concrete project requirement justifies it. Document the narrow exception and its retention, access, and cost implications.
