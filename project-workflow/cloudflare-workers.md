# Cloudflare Workers deployment pattern

Use this as the current default deployment pattern for small webhook-based bots in the connected project family when the user has not selected another platform and the product requirements fit Cloudflare Workers. It is optional for unrelated projects and does not override a user's platform choice.

## GitHub to production

- Connect the project's GitHub repository to Cloudflare Workers Builds and select the production branch explicitly.
- Configure a production deploy command such as `npx wrangler deploy`, and verify that automatic builds are enabled for pushes to that branch.
- Once this connection and production behavior are explicitly authorized and documented, a push to the configured production branch is the deployment action. Do not ask for a second manual deployment and do not run a separate deployment command during ordinary work.
- Keep the Worker configuration in `wrangler.toml` where Wrangler is used. Keep repository/build connection settings in Cloudflare Workers Builds; do not imply that `wrangler.toml` alone configures the GitHub connection.
- Store bot tokens, webhook secrets, and production credentials as Cloudflare secrets or protected build variables. Never commit their values.
- Keep migrations and production data changes separate from code deployment. A code push must not silently alter, recreate, or reset production data.

## Choosing resources

- Use D1 when the project needs relational SQL storage and its workload fits D1's current limits. Bind each production database explicitly and keep preview or development databases separate.
- Add a Cron Trigger only when the product needs scheduled work. Keep the schedule in project configuration and document how scheduled and webhook paths coordinate shared state.
- Do not assume GitHub's repository allowance is the Cloudflare deployment allowance. A GitHub repository can exist without a Worker; Cloudflare limits Worker scripts, Cron Triggers, D1 databases, build minutes, and concurrent builds separately.
- Check Cloudflare's current [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [Workers Builds limits and pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/), and [D1 limits](https://developers.cloudflare.com/d1/platform/limits/) when creating projects or approaching account limits. Limits and plan terms can change.

## Verification and exceptions

- Verify the repository, branch, automatic-build setting, production deploy command, bindings, and schedule before relying on automatic production deployment.
- Report a failed or skipped build when it affects the latest authorized production commit. Do not describe a queued build as a successful deployment.
- A project may use another provider or a manually controlled release process when the user or project requirements call for it. Document that choice locally instead of applying this pattern by assumption.