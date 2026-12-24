# Cloudflare Workers deployment pattern

Use this guidance when Cloudflare Workers is selected. For a Telegram bot, the more specific [Telegram bot deployment on Cloudflare Workers](telegram-bot-cloudflare.md) standard takes precedence and defines the complete default setup.

## Default deployment

- For small webhook-based applications, prefer GitHub connected to Cloudflare Workers Builds.
- The GitHub repository is the source of truth; the configured production branch (normally `main`) is built and deployed automatically on each matching push.
- Keep the build command, deploy command, root directory, and watch paths in Cloudflare Workers Builds aligned with the repository configuration. The common defaults are `npm install`, `npm run deploy`, and `/`.
- Do not add a parallel GitHub Actions deployment workflow or manually deploy after a successful Workers Builds deployment.
- Verify an actual Build deployment before treating the integration as operational.
- Keep secrets in Cloudflare Worker Secrets or other protected secret stores. Never commit credential values.

## Data and scheduled work

- Use D1 when relational SQL storage fits the workload. Keep production bindings explicit and development/preview databases separate.
- Keep production schema migrations separate from code deployment. Never silently recreate, reset, or mutate production data as part of an ordinary deploy.
- Use a manually triggered migration workflow only when the project needs it; for D1, scope its Cloudflare API token to Account → D1 → Edit for the relevant account.
- Add Cron Triggers only for a real scheduled product requirement. A webhook-based bot does not need a Cron Trigger by default.

## Telegram bot setup

For the full GitHub App permissions, Workers Builds configuration, Worker secrets, webhook registration, D1 migration credentials, and owner-facing setup steps, read:

- [Agent procedure](telegram-bot-cloudflare.md)
- [Step-by-step setup guide for the project owner](../project-setup/telegram-bot-cloudflare-setup.md)

Do not invent a different infrastructure pattern when these standards already fit. A documented, user-authorized project exception is allowed when technical requirements demand it.

## Limits

Check Cloudflare's current [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [Workers Builds limits and pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/), and [D1 limits](https://developers.cloudflare.com/d1/platform/limits/) when creating projects or approaching account limits. Limits and plan terms can change.
