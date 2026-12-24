# Diagnostics and troubleshooting

Use this workflow when investigating a defect, debugging unexpected behavior, diagnosing an outage, or repairing an existing implementation.

## 1. Establish the observed problem

- Describe the exact behavior reported by the user and the expected behavior
- Preserve the user's reproduction steps, screenshots, timestamps, error messages, and relevant context
- Inspect the current repository, deployed version, configuration, and runtime state as relevant; do not rely on remembered or stale code
- Separate confirmed facts from hypotheses
- Do not assume that a visible symptom identifies the failing component

## 2. Trace the complete path

Follow the operation through the system from its origin to its visible result.

- Identify the entry point, intermediate handlers, external services, storage, and final response
- Check where the operation can fail, time out, be rejected, be ignored, or be treated as stale
- Compare the code in the repository with the version actually running in production
- Inspect relevant logs, status endpoints, database records, deployment history, and service responses when available
- Prefer read-only inspection before changing code or production state
- Do not infer that an event was never delivered merely because it is absent from one table; inspect retry, rollback, cleanup, and error-handling paths too

## 3. Collect useful diagnostics

When existing observability is insufficient, add the smallest safe diagnostic mechanism needed to expose the failure.

- Capture the operation type, relevant non-sensitive identifiers, stage, timestamp, and actionable error details
- For user interactions, record the interaction type and safe action identifier when useful
- Preserve the original error and stack trace where available
- Use structured logs or a dedicated diagnostic record rather than vague messages
- Never log secrets, access tokens, passwords, full authorization headers, or unnecessary personal data
- Bound diagnostic storage and define a retention period
- Make diagnostic failures non-fatal where possible, so logging does not hide the original error
- Avoid returning internal error details to end users
- Do not add permanent diagnostic infrastructure if a temporary, narrower method is sufficient

## 4. Identify the cause before fixing

- Reproduce the issue or obtain evidence that identifies the failing stage
- Distinguish the root cause from secondary symptoms and retry effects
- Check whether an error is caused by application logic, stale state, external API behavior, permissions, configuration, deployment mismatch, or infrastructure
- If evidence is incomplete, continue read-only investigation or explain exactly what evidence is missing
- Do not make speculative code changes or repeatedly redeploy different guesses

## 5. Make the smallest complete repair

- Fix the demonstrated cause, not just the visible symptom
- Preserve established behavior and data unless a change is required to resolve the defect
- Handle expected external failures and timeouts deliberately
- Keep error handling from accidentally preventing the main operation when the failed step is non-essential
- Add or update diagnostics only as needed to make future failures understandable
- Review related paths for the same failure mode without expanding into unrelated refactoring

## 6. Verify the actual result

Verification must cover both the code change and the environment where the user experiences the problem.

- Run only the checks required by the applicable project standards or explicitly requested by the user
- Confirm that the intended commit contains the fix
- If deployment is authorized, inspect the deployment result and verify that the new version is receiving traffic
- Do not treat a successful GitHub commit, a green syntax check, or a started deployment as proof that production was updated
- Reproduce the original user action after deployment when possible
- Inspect the resulting state and diagnostics to confirm that the original failure is gone and the intended behavior occurs
- If verification cannot be completed, state exactly what is fixed in code and what remains unverified in production

## 7. Keep the user close to every required action

When the user must do something to unblock diagnosis, repair, configuration, or verification:

- Give a direct clickable link to the exact relevant page, resource, workflow, log, or settings screen
- Prefer a verified deep link over instructions such as "open GitHub", "go to Cloudflare", or a generic service homepage
- Link directly to the repository file, GitHub Actions run, workflow dispatch page, repository secrets page, Cloudflare Worker, or other specific resource whenever its URL is known and verified
- Put the link first, followed by the exact button, setting, permission, or value the user needs to change
- Give a short breadcrumb only for steps that cannot be linked directly
- Never invent a deep link or expose secret values in URLs
- Explain what the user should see after the action and what result or screenshot to send back
- Do not ask the user to navigate manually when a useful direct link can be provided

Follow the [Communication workflow](communication.md) for the canonical rules on external-interface links and user instructions.

## 8. Report the outcome precisely

A useful diagnostic or repair report states:

- What was observed
- What the evidence established as the cause
- What changed and where
- What was actually verified, including the deployed version when relevant
- What remains blocked or unverified, with a direct link to the exact action the user needs to take

Never describe a suspected cause as confirmed. Never say an issue is fixed until the relevant behavior has been verified at the level the user actually experiences it.
