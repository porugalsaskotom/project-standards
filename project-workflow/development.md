# Development workflow

Use this workflow when changing code. Follow the project's existing architecture and more specific local conventions.

## Before changing code

- Inspect the relevant files and understand the existing structure
- Read the project's `README.md`, `AGENTS.md`, and relevant local instructions
- Identify the smallest change that fully addresses the task
- Preserve existing behavior and compatibility unless the user asks to change them
- Check for an existing pattern before introducing a new abstraction, dependency, or tool
- Explain significant architectural, security, cost, or maintenance trade-offs before choosing an approach

## Making changes

- Keep changes focused; avoid unrelated refactoring, formatting churn, and speculative features
- Reuse existing patterns and dependencies where practical
- Do not introduce frameworks, build tools, servers, external services, or dependencies without a clear need; discuss significant additions first
- Separate data, configuration, presentation, and application logic where appropriate
- Prefer simple, maintainable solutions over unnecessary abstraction
- Preserve established file and directory conventions unless there is a reason to change them
- Do not add secrets, credentials, API keys, or unnecessary personal data to source control
- Update documentation when a change affects setup, structure, configuration, behavior, or development workflow
- Follow [Architecture and data design](architecture.md) for module boundaries, extensibility, dependencies, and persisted data when relevant
- When investigating or fixing a defect, follow [Diagnostics and troubleshooting](diagnostics-and-troubleshooting.md)

## Documentation maintenance

- Keep documentation concise but complete
- Maintain one canonical source for each rule or topic; link to it rather than repeating it
- Integrate changes into the appropriate existing section instead of appending disconnected notes
- Remove or revise obsolete, redundant, contradictory, or no-longer-useful content
- Preserve information needed to understand, use, develop, and maintain the project
- Document extension points when the project is designed to support them

## Tests and verification

These are defaults, not universal restrictions. Follow any more specific project instructions or the user's direct instructions when they differ.

By default, do not write or add tests, and do not run existing tests. Do not create test suites, testing infrastructure, build checks, linters, CI workflows, or other automated verification. Do these only when the user explicitly asks for them or the project-specific instructions require them. Do not ask the user for confirmation when the applicable project rules already determine whether verification should be performed.

When tests or verification are required or requested:

- Choose checks proportionate to the change
- Report exactly what was run and what the result showed
- Never claim a check passed unless it was actually run and its result was observed

Do not routinely list checks that were not run. Mention an omitted check only when it is materially relevant to understanding a limitation, risk, or incomplete task.

## Default Git workflow

By default, work directly on `main`. Do not create feature branches or pull requests unless the user explicitly requests a different workflow or an authorized, documented project-specific exception applies.

1. Make the smallest focused changes needed
2. Inspect the complete diff against the current `main`
3. Review changed content for correctness, scope, accidental edits, and consistency
4. Commit the requested changes directly to `main`
5. Do not rewrite published history or force-push
6. Do not deploy, publish, or release unless the user requested it or clearly authorized it

## Communication and reporting

- Treat these workflow rules as defaults. More specific project instructions take precedence for that project; the user's direct instructions in the current task take precedence over both
- Do not ask the user to reconfirm a default that is already established by these rules or the project's instructions
- Keep progress and completion reports concise and focused on what changed, where, and the resulting commit when applicable
- Do not routinely add boilerplate disclaimers about tests, linters, builds, deployment, or other actions that were not performed
- Explicitly communicate material problems, limitations, risks, or decisions that need the user's input
- Be precise about what was actually done; never imply that an action or verification occurred when it did not

## Delivery

- Report the main files or areas changed and any remaining material limitations
- Keep the final explanation concise and understandable
- Do not deploy, publish, release, or perform destructive actions without authorization
