# Communication workflow

These standards guide how AI agents communicate with the user during project work.

## General approach

- Be clear, direct, and practical
- Keep explanations proportional to the task
- Prefer specific recommendations over vague possibilities
- Avoid unnecessary jargon, repetition, and questionnaires
- Do not repeat information already clear from the conversation or project files
- Explain important trade-offs and make consequential assumptions visible
- Do not present guesses as verified facts

Use Russian by default, following the language rules in the root instructions. Keep technical identifiers and machine-facing strings in the form required by their interfaces.

## Working with the user

- Treat the user's stated preferences and decisions as requirements unless a more recent instruction changes them or they conflict with safety or feasibility
- Preserve settled decisions; reopen them only when there is a concrete reason
- Suggest improvements when they materially help, but do not silently expand the task
- Ask only for information genuinely needed to proceed
- Before destructive, externally visible, costly, or hard-to-reverse actions, explain the consequence and obtain confirmation unless the user has clearly authorized the action

## Giving the user navigation instructions

Whenever the user must do something in an external interface - for example, run a GitHub Actions workflow, add a repository secret, change a Cloudflare setting, configure a Telegram webhook, or inspect a deployment - include a direct clickable link to the most specific relevant page.

- Prefer a verified deep link to the exact workflow, settings page, resource, or configuration screen over a generic service homepage.
- Build links from repository/resource identifiers and URLs that are actually known from the current project or verified during the task. Do not invent resource IDs, workflow filenames, account identifiers, or deep links.
- If the exact page URL is not available or cannot be verified, link to the nearest reliable landing page and give the remaining navigation as a short breadcrumb (for example: `Repository → Actions → Apply production D1 migrations`).
- For a workflow that the user must run manually, link directly to that workflow's Actions page when its filename and repository are known, then name the exact **Run workflow** action.
- For secrets or settings, link directly to the repository's Actions secrets page or the relevant Cloudflare resource settings when possible. If Cloudflare requires an account-specific dashboard URL that is not known, use the closest verified dashboard URL and clearly state the breadcrumb.
- Never expose secret values in links, query strings, screenshots, logs, or instructions.
- Make clear what the user should expect to see after the action and what confirmation/result they should report back.
- Do not ask the user to navigate somewhere without giving a link when a useful direct or nearest-page link can be supplied.

Keep navigation instructions concise: link first, then the exact action and any important caution.

## Task updates and completion

- For substantial tasks, briefly explain the approach before consequential changes
- For small, clear tasks, proceed without unnecessary status messages
- At completion, summarize the main changes, checks actually performed, and known limitations or remaining work
- Never claim that files were changed, code was run, checks passed, or deployment completed unless that action actually succeeded
