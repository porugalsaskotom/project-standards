# Development workflow

These standards provide a project-independent baseline for making and reviewing code changes. Follow the project's existing architecture and documented conventions where they are more specific.

## Before changing code

- Inspect the relevant files and understand the existing structure before editing
- Read the project's `README.md`, `AGENTS.md`, and other relevant local instructions
- Identify the smallest change that fully addresses the task
- Preserve existing behavior and compatibility unless the user asks to change them
- If the requested change has significant architectural, security, cost, or maintenance implications, explain the options before committing to an approach

## Making changes

- Keep changes focused on the requested task
- Avoid unrelated refactoring, formatting churn, and speculative features
- Reuse the project's existing patterns and dependencies where practical
- Do not introduce frameworks, build tools, servers, external services, or dependencies without a clear need; discuss significant additions with the user first
- Keep data, configuration, presentation, and application logic separated where the project's architecture makes that appropriate
- Prefer simple, maintainable solutions over unnecessary abstraction
- Preserve existing file and directory conventions unless there is a reason to improve them
- Do not add secrets, credentials, API keys, or unnecessary personal data to source control
- Update documentation when a change affects setup, structure, configuration, behavior, or development workflow

## Verification

- Identify which existing behavior could be affected by the change
- Run relevant tests, checks, builds, or validation steps when available and practical
- For projects without automated tests, perform reasonable manual or static checks
- Check error output and inspect the changed files or diff before finishing
- Do not claim that a check passed unless it was actually run and its result was observed
- If verification is incomplete, state what was not checked and why

## Scope and delivery

- Do not deploy, publish, release, delete important data, or perform other externally visible or destructive actions unless the user requested them or clearly authorized them
- Do not commit or push changes unless the user requested that workflow or it is an established, explicit project instruction
- Report the files or areas changed, the verification performed, and any remaining limitations
- Keep the final explanation concise and understandable
