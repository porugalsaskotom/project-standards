# Development workflow

These standards provide a project-independent baseline for making and reviewing code changes. Follow the project's existing architecture and documented conventions where they are more specific.

## Before changing code

- Inspect the relevant files and understand the existing structure before editing
- Read the project's `README.md`, `AGENTS.md`, and other relevant local instructions
- Identify the smallest change that fully addresses the task
- Preserve existing behavior and compatibility unless the user asks to change them
- If the requested change has significant architectural, security, cost, or maintenance implications, explain the options before committing to an approach
- Before introducing a new pattern, abstraction, or dependency, check whether the project already has an established mechanism for the same purpose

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
- Follow [Architecture and data design](architecture.md) for module boundaries, extensibility, dependencies, and persisted data when relevant

## Documentation maintenance

- Treat documentation as part of the project, not as a place to accumulate notes indefinitely
- Write requirements and instructions in clear, precise, unambiguous, and actionable language
- Keep documentation concise while preserving all information needed to understand, use, develop, and maintain the project
- Avoid duplicating the same information across files; maintain one canonical source for each rule or topic and link to it where useful
- When adding or changing information, review the surrounding documentation and integrate the update into the appropriate section
- Periodically review relevant documentation, especially after significant project changes
- Remove or revise information that is obsolete, redundant, contradictory, or no longer useful
- Do not shorten documentation at the expense of essential context, constraints, or operational steps
- Document extension points and the steps for adding new variants when a project is designed to support them

## Verification

- Identify which existing behavior could be affected by the change
- Run relevant tests, checks, builds, or validation steps when available and practical
- Test domain rules and application use cases independently from interfaces or external services where practical
- Include boundary conditions, invalid input, and regression scenarios for behavior that could be affected
- When data formats or persisted records change, test migration behavior and compatibility with existing data
- For projects without automated tests, perform reasonable manual or static checks
- Check error output and inspect the changed files or diff before finishing
- Do not claim that a check passed unless it was actually run and its result was observed
- If verification is incomplete, state what was not checked and why

## Default Git workflow

Unless the user or the project explicitly requires another process, use a direct-to-default-branch workflow:

1. Work directly on the repository's default branch (normally `main`); do not create a feature branch
2. Make the smallest focused changes needed for the task
3. Prepare and inspect the complete diff against the current default branch before committing
4. Review every changed line for correctness, scope, accidental edits, and consistency with the existing project
5. Run the relevant checks and resolve any issues found before committing
6. Commit the reviewed changes directly to the default branch; do not create a pull request
7. Keep commits as the project's change history and convenient rollback points; do not rewrite published history or force-push
8. After the commit, verify any relevant automated build or deployment when the project uses one; report only results that were actually observed

A different workflow, such as feature branches and pull requests, should be used only when the user explicitly requests it or the project has a documented requirement for it. Repository-specific instructions may clarify the direct workflow but should not silently replace this shared default.
## Scope and delivery

- Do not deploy, publish, release, delete important data, or perform other externally visible or destructive actions unless the user requested them or clearly authorized them
- Do not commit or push changes unless the user requested that workflow or it is an established, explicit project instruction
- Report the files or areas changed, the verification performed, and any remaining limitations
- Keep the final explanation concise and understandable
