# Telegram bot deployment on Cloudflare Workers

This is the default infrastructure workflow for a small Telegram bot hosted on Cloudflare Workers, unless the user explicitly chooses another platform or the product has requirements this setup cannot meet.

It defines the agent's expected architecture and operating procedure. The companion [logging and diagnosis standard](telegram-bot-logging.md) defines the default persistent logs and troubleshooting workflow. The [setup guide for the project owner](../project-setup/telegram-bot-cloudflare-setup.md) contains the dashboard steps, credentials, permissions, and one-time setup instructions.

## Default architecture

```text
Agent changes code
      |
      v
GitHub repository (main)
      |
      | push / commit
      v
Cloudflare Workers Builds
      |
      | automatic build and deploy
      v
Cloudflare Worker <---- Telegram webhook
      |
      v
Cloudflare D1 (only when persistent SQL data is needed)
```

- GitHub is the source of truth for code.
- Work directly on `main`, following the shared Development workflow, unless the user requests otherwise.
- Cloudflare Workers Builds is the only default code deployment mechanism.
- A push to the configured production branch triggers the build and deployment. Verify the resulting Cloudflare deployment before claiming it succeeded.
- The normal deploy command is the repository's existing package script, usually `npm run deploy` (which invokes Wrangler). Keep the Cloudflare build command and deploy command consistent with the repository's `package.json`.
- Do not create a GitHub Actions deployment workflow or use a separate Wrangler/API deployment path when Workers Builds is configured and working.
- Do not ask the user to manually deploy after an ordinary commit. Do not issue a second deploy after Workers Builds has already deployed the commit.
- Do not use a Cron Trigger unless the bot has an actual scheduled-work requirement. Webhook bots do not need a periodic poller by default.

## One-time platform setup

Follow the owner-facing [setup guide](../project-setup/telegram-bot-cloudflare-setup.md). The agent should guide the user through the following, in order:

1. Create or select the Cloudflare Worker and, if needed, D1 database.
2. Install/authorize the Cloudflare Workers and Pages GitHub App and grant it access to this repository. A repository shown in Cloudflare is not necessarily connected if the GitHub App has lost repository access.
3. Connect the repository in Worker Settings → Builds; select `main`, set the root directory, build command, and deploy command, and keep builds enabled.
4. Add runtime values to the Worker in Cloudflare Variables and Secrets. Use encrypted secrets for credentials and ordinary variables for non-secret configuration.
5. Register the Telegram webhook once, with the actual Worker URL, webhook secret, and the update types the bot handles.
6. If D1 is used, apply initial production migrations separately from deployment.
7. Make a harmless test commit and verify a new Cloudflare deployment with source Build, the expected commit, and Ready status. Then verify the bot in Telegram.

Do not treat an existing GitHub integration or a configured Builds page as proof of successful deployment. Verify an actual Build deployment.

## Build and deployment verification

A push, a triggered build, a successful build, and an active production deployment are different states. Do not report deployment success based only on seeing that a build was triggered.

For each change that is expected to deploy:

1. Identify the exact Git commit pushed to the configured production branch.
2. Find the corresponding Cloudflare Workers Builds run and verify its source repository, branch, and commit.
3. Inspect the build output when the run fails; report the actual failing step and error rather than inferring the cause from the GitHub push or a generic status.
4. Confirm that the build completed successfully and that the resulting deployment/version is active for the intended Worker.
5. For a Telegram bot change, exercise a representative Telegram interaction and inspect its outcome. For logging changes, also verify that the expected events are searchable and that Observability settings remain enabled.

When using Cloudflare APIs or tools to inspect build history or deployments, use the identifier required by that specific endpoint. Do not assume the human-readable Worker name is interchangeable with an immutable script tag, deployment ID, or other resource identifier. Discover the correct identifier from the Worker/build metadata and pass it unchanged. Keep these identifiers distinct in notes and diagnosis.

If the build is still running, say that deployment is pending. If the build succeeded but activation or runtime behavior has not been verified, state that distinction clearly. Never claim a production fix is verified until the relevant deployed version and behavior have been checked.

## Runtime configuration and secrets

- Keep the Telegram bot token and webhook verification secret in Cloudflare Worker secrets, never in source control, README files, or GitHub Actions unless a one-time operation specifically requires them.
- Keep non-secret identifiers, such as an owner Telegram ID, as Worker variables when appropriate.
- Use the names already expected by the project's code. Do not invent or rename environment bindings without updating the implementation and setup documentation together.
- Never ask the user to paste secrets into chat. Have them enter credentials directly into Cloudflare/GitHub secret fields or secure local prompts.
- A Workers Builds API token selected/configured in the Cloudflare Builds integration is separate from an API token used by a GitHub Actions migration workflow. Do not copy one into the other.

## Telegram webhook lifecycle

- Register the webhook once during initial setup, or again only when its URL, webhook secret, or required update types change.
- Do not create a workflow that re-registers the webhook on every code push.
- Use the webhook endpoint and accepted update types implemented by the project. Include `callback_query` when the bot uses inline keyboard callbacks; include other update types only when handled.
- Keep the registration method documented and safe. It must not print bot tokens, webhook secrets, or full Telegram API URLs to logs.
- After registration, verify the webhook and exercise at least one representative Telegram interaction.

## D1 migrations

- Keep production schema changes separate from Worker deployment. A normal code deployment must not silently modify, recreate, or reset production data.
- Keep SQL migrations versioned in the repository and apply them in order.
- The simplest default for projects using D1 is one manually triggered GitHub Actions workflow, named clearly (for example, `Apply production D1 migrations`). It should run Wrangler's remote migration command and only apply pending migrations.
- This is the only default GitHub Actions workflow for this infrastructure pattern. Do not add deploy or webhook-registration workflows.
- The migration workflow uses two GitHub repository secrets: `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. Scope the API token to the required Cloudflare account and Account → D1 → Edit only. Do not grant Workers Scripts permissions for migrations.
- If a project does not use D1, do not add the migration workflow or these two secrets.
- Do not delete or reset production data. Apply a migration only when the schema change is part of the user's authorized task.
- Do not add Telegram bot credentials to GitHub Actions secrets for ordinary operation. The Worker already holds its runtime credentials.

## Agent operating procedure

Before creating or changing a Telegram bot's infrastructure:

1. Read this document and the owner-facing setup guide.
2. Inspect the existing repository, `package.json`, Wrangler configuration, Cloudflare bindings, Worker variables/secrets documentation, and existing workflows.
3. Reuse the established Cloudflare Workers Builds connection and scripts where possible. Do not invent a new deployment architecture.
4. Record the exact runtime variable names, webhook path, accepted Telegram update types, D1 database name/binding, and migration command for the project.
5. Ask the user to perform only dashboard actions that require their account or secret values. Give one clear step at a time when guiding them through UI setup.
6. Never request or expose secret values in chat.
7. Verify a real Build deployment and Telegram behavior before declaring setup complete.

For an existing bot, first audit its actual configuration. Do not assume it matches this standard merely because it uses Cloudflare.

## Allowed project-specific exceptions

A different deployment workflow, CI pipeline, scheduled trigger, provider, or migration mechanism is allowed only when the user requests it or a concrete technical requirement justifies it. Explain the reason and document the narrow exception in the project. Do not silently replace this default with a more complicated setup.
