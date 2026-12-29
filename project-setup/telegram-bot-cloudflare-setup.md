# Telegram bot setup: GitHub, Cloudflare, and Telegram

This is the owner-facing, step-by-step setup guide for the default Telegram bot infrastructure. It is written for a project using GitHub, Cloudflare Workers Builds, Telegram webhooks, and optionally Cloudflare D1.

The matching agent procedure is [Telegram bot deployment on Cloudflare Workers](../project-workflow/telegram-bot-cloudflare.md). That document tells an AI agent what architecture to use; this guide tells the project owner what to click and which values to create.

## 1. What the finished setup looks like

```text
GitHub (main)
    |
    | every push to main
    v
Cloudflare Workers Builds
    |
    | npm install
    | npm run deploy
    v
Cloudflare Worker <---- Telegram webhook
    |
    v
Cloudflare D1 (optional)
```

Normal code changes require only a Git commit/push to `main`. Cloudflare builds and deploys automatically. Do not manually start a GitHub Actions deployment.

The default GitHub Actions setup contains only one workflow, and only when the project uses D1:

- `Apply production D1 migrations` - manually run when a new SQL migration must be applied to production.

There is no separate deploy workflow and no recurring webhook-registration workflow.

## 2. Connect GitHub to Cloudflare

### 2.1 Grant the Cloudflare GitHub App access

1. Open GitHub → Settings → Applications → Installed GitHub Apps.
2. Find **Cloudflare Workers and Pages** and click **Configure**.
3. Under **Repository access**, select **Only select repositories** if you want least-privilege access.
4. Click **Select repositories** and add the bot repository. Keep any other repositories that already use this integration, such as Reminder.
5. Click **Save**.

If Cloudflare later displays a warning that the project is disconnected from your Git account, check this GitHub App access first. The repository can remain visible in Cloudflare even when the GitHub App no longer has permission to it.

### 2.2 Configure Workers Builds

1. Open Cloudflare Dashboard → Workers & Pages → the bot Worker → Settings → Builds.
2. Connect/select the GitHub repository.
3. Set the production branch to `main`.
4. Use these defaults, adjusting only to match the repository's package scripts:
   - Build command: `npm install`
   - Deploy command: `npm run deploy`
   - Root directory: `/`
5. Make sure **Disable builds** is off.
6. Keep the build watch path broad (for example, `*`) if every commit to `main` should deploy. If paths are narrowed, understand that commits outside those paths will not trigger deployment.
7. Select the Workers Builds token offered by Cloudflare in the Builds configuration, if the UI asks for one. This is managed by the Cloudflare Builds integration; it is not the D1 API token described below.

After the first setup, make a harmless documentation commit to `main`. Open the Worker → Deployments and verify:
- a new deployment corresponds to the test commit;
- the source is **Build** (not Wrangler or Dashboard);
- the deployment status is **Ready**;
- the new version receives 100% traffic.

Do not remove any old deployment workflow until this Build test succeeds.

## 3. Configure Worker runtime values

Open Cloudflare Dashboard → Workers & Pages → the bot Worker → Settings → Variables and Secrets.

Add the exact names expected by the project's code:

- Telegram bot token - add as an encrypted **Secret**. Get it from Telegram's `@BotFather` when creating the bot.
- Telegram webhook secret - add as an encrypted **Secret**. Generate a high-entropy random value made only of characters accepted by Telegram's webhook secret header (letters, digits, underscore, hyphen). Use the same value when registering the webhook.
- Owner/user IDs or other non-secret settings - add as ordinary **Variables** where the implementation expects them. For example, a numeric owner Telegram ID can be obtained from a trusted Telegram ID bot such as `@userinfobot`.

Use the exact environment variable names in the project's code and local `AGENTS.md`. Do not assume every bot uses the same names. Do not put any of these values in Git, README, issue comments, or ChatGPT messages.

Save the Worker configuration and ensure the values are available to the production environment.

## 3.1 Enable persistent Worker logs

1. Open the Worker → Settings / Observability (the dashboard location may vary) → Logs.
2. Enable Workers observability and invocation/request logs.
3. Enable persistent log storage.
4. Keep logging enabled during normal operation; do not wait until a bot stops responding.
5. After deployment, send a harmless Telegram command and verify that its Worker invocation and application log events are searchable.

Follow the shared [Telegram bot logging and diagnosis standard](../project-workflow/telegram-bot-logging.md) for which events to record, what must never be logged, and how an agent investigates a reported failure.

## 4. Register the Telegram webhook once

Webhook registration is a one-time setup action, not a deployment step.

1. Read the project's configured Worker URL and webhook path from its Wrangler configuration or project documentation. The usual URL shape is `https://<worker-name>.<account-subdomain>.workers.dev/<webhook-path>`.
2. Use the bot token from BotFather and the same webhook secret saved in Worker Secrets.
3. Register the webhook using Telegram Bot API `setWebhook`. The request must include:
   - `url`: the exact production webhook URL;
   - `secret_token`: the Worker webhook secret;
   - `allowed_updates`: the update types the code actually handles. Include `callback_query` if inline buttons are used.
4. Use a project's secure helper script or another safe local method when available. Do not paste tokens into shell commands that may be saved in shell history, and do not print the full Bot API URL to logs.
5. Verify Telegram confirms the registration, then send `/start` and test a representative button/action.

Register again only if the Worker URL, webhook secret, or accepted update types change. Do not create a workflow that runs on every commit just to call `setWebhook`.

## 5. Configure D1 and production migrations (only if the bot uses D1)

### 5.1 Create/bind the database

1. Create the D1 database in Cloudflare if it does not already exist.
2. Add the production database binding and its database ID to `wrangler.toml` (or the project's chosen Wrangler config).
3. Keep the binding name, database name, and migration directory consistent with the code and package scripts.
4. Keep local/preview data separate from production data.

### 5.2 Create a restricted Cloudflare API token

This token is for the manual GitHub Actions migration workflow only. It is not the Workers Builds token and is not a Telegram token.

1. In Cloudflare, open your profile menu → **My Profile** → **API Tokens**.
2. Click **Create Token** and choose **Create Custom Token** / **Start from scratch**.
3. Give it a descriptive name such as `<project>-d1-migrations`.
4. Add one permission:
   - Scope: **Account**
   - Resource: **D1**
   - Permission: **Edit**
5. Under Account Resources, include only the Cloudflare account containing this project's D1 database. Do not choose all accounts unless there is a specific reason.
6. Choose an expiration that matches the maintenance policy. A token with no expiration avoids scheduled replacement but increases the impact of accidental exposure; a finite expiration is preferable when you can maintain rotation.
7. Create the token and copy it immediately. Cloudflare shows the full value only once. Store it securely; never send it in chat or commit it.

No Workers Scripts permission is required for a D1 migration token.

### 5.3 Find the Cloudflare Account ID

Use the Cloudflare dashboard for the account that contains the production D1 database. Open the account's overview/home or the Worker/D1 resource details and copy the **Account ID**. Do not confuse it with the D1 database ID, Worker name, zone ID, or API token.

### 5.4 Add GitHub Actions secrets

In GitHub, open the bot repository → Settings → Secrets and variables → Actions → Repository secrets.

Add exactly these two secrets for the migration workflow:

| Secret name | Value |
|---|---|
| `CLOUDFLARE_API_TOKEN` | The restricted D1 Edit API token created above |
| `CLOUDFLARE_ACCOUNT_ID` | The Cloudflare Account ID containing the D1 database |

Do not add Telegram bot credentials to GitHub Actions for normal bot operation. Telegram runtime secrets belong in Cloudflare Worker Secrets.

### 5.5 Apply migrations

1. Add a new, sequential SQL migration file to the repository's migrations directory.
2. Review the SQL carefully. Production migrations change persistent data and may be difficult to reverse.
3. Commit the migration to `main`. Cloudflare Workers Builds may deploy the Worker code, but it does not automatically apply the D1 migration.
4. Open GitHub → Actions → **Apply production D1 migrations** → **Run workflow**.
5. Confirm the run succeeds before relying on code that requires the new schema.

Run this workflow only when there is a new production migration. Ordinary code commits do not need it.

## 6. Final verification checklist

- [ ] Cloudflare GitHub App has access to the correct repository.
- [ ] Workers Builds uses the correct repository and production branch `main`.
- [ ] Build command, deploy command, root directory, and build watch paths are correct.
- [ ] A test commit produced a **Build → Ready** deployment with the expected commit.
- [ ] Runtime Telegram secrets and non-secret variables are configured in the Worker.
- [ ] Telegram webhook is registered with the correct URL, secret, and allowed update types.
- [ ] `/start` and at least one representative interaction work in Telegram.
- [ ] If D1 is used, the production database binding is correct and initial migrations are applied.
- [ ] If the manual migration workflow is used, GitHub has only the two required Cloudflare migration secrets and the API token has Account → D1 → Edit only.

## 7. Ongoing work

For ordinary development:
1. The agent changes code and commits to `main` according to the shared Git workflow.
2. Cloudflare Workers Builds automatically builds and deploys.
3. The agent checks the Build deployment result when deployment verification is part of the task.
4. The user tests the bot when real Telegram interaction is required.

No manual deploy, deploy workflow, repeated webhook registration, or D1 migration is needed for an ordinary code change.
