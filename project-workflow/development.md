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

## Documentation maintenance

- Keep documentation concise but complete
- Maintain one canonical source for each rule or topic; link to it rather than repeating it
- Integrate changes into the appropriate existing section instead of appending disconnected notes
- Remove or revise obsolete, redundant, contradictory, or no-longer-useful content
- Preserve information needed to understand, use, develop, and maintain the project
- Document extension points when the project is designed to support them

## Tests and verification

By default, do not write or add tests, and do not run existing tests. Do not create test suites, testing infrastructure, build checks, linters, CI workflows, or other automated verification. Do these only when the user explicitly asks for them or gives a different instruction.

When the user requests tests or verification:

- Agree on the scope first if it is not clear
- Choose checks proportionate to the change
- Report exactly what was run and what the result showed
- Never claim a check passed unless it was actually run and its result was observed

If verification was not requested or was not performed, state that plainly when relevant.

## Default Git workflow

Unless the user or project explicitly requires another process:

1. Work directly on the default branch, normally `main`; do not create a feature branch
2. Make the smallest focused changes needed
3. Inspect the complete diff against the current default branch
4. Review changed content for correctness, scope, accidental edits, and consistency
5. Commit the requested changes directly to the default branch; do not create a pull request
6. Do not rewrite published history or force-push
7. Do not deploy, publish, or release unless the user requested it or clearly authorized it

A different workflow should be used only when the user explicitly requests it or a clearly documented project-specific process requires it.

## Delivery

- Report the main files or areas changed and any remaining limitations
- Keep the final explanation concise and understandable
- Do not deploy, publish, release, or perform destructive actions without authorization
