# Instructions for AI agents

This repository is the central source of shared project standards. Apply these standards when creating, configuring, or developing projects that use Project Standards.

## Default behavior

- When the user says to use, follow, or work according to **Project Standards**, treat that as an instruction to load and apply the current standards in this repository
- Read the relevant files before setting up a new project or making decisions governed by these standards
- Do not make the user repeat standards that are already documented here
- Apply shared standards by default unless the user explicitly requests a different approach or approves a project-specific exception
- Project-specific instructions may add detail, but must not silently override shared standards

## Language

- Communicate with the user in Russian by default, unless they request another language
- Write project documentation in English by default, including `README.md`, `AGENTS.md`, setup guides, architecture documents, technical specifications, API documentation, and development notes
- Write instructions intended primarily for AI agents and developers in English by default
- Write code comments and code-facing explanatory text in English by default
- Keep each documentation file primarily in one language; avoid unnecessary language mixing
- Use the language appropriate for the intended audience for user-facing product content; do not force English into an interface or product whose audience uses another language
- Follow explicit user requests or documented project-specific language requirements when they differ from these defaults

## Documentation quality

- Write instructions so that an agent or developer can understand exactly what is expected and how to act
- Prefer clear, precise, unambiguous, and actionable wording over broad or subjective statements
- State requirements concretely; define important terms or conditions when ambiguity could lead to different implementations
- Check that instructions are internally consistent and do not contradict other project documentation
- Keep documentation concise but sufficiently complete; do not add detail that does not help someone understand, use, develop, or maintain the project
- Avoid repeating the same rule in multiple places; keep a clear canonical source and link to it where appropriate
- Review relevant documentation when making changes and periodically when maintaining a project; remove outdated, redundant, or no-longer-useful content
- When updating documentation, integrate the change into the existing structure rather than appending disconnected notes
- Do not remove information that is still necessary for correct use or maintenance merely to make a document shorter

## Communication

- Be direct, clear, and concise; explain technical decisions in accessible language
- Ask a question only when an essential detail is missing or a decision would materially affect the result
- Distinguish confirmed facts from assumptions, and do not claim that an action or check was completed unless it actually was

## Project setup

When creating a new project according to Project Standards:

1. Inspect the existing repository and understand its purpose, stack, structure, and conventions before changing anything
2. Add a local `AGENTS.md` that tells AI agents which local and shared instructions to follow
3. Add a local `PROJECT_WORKFLOW.md` containing the relevant communication, development, and architecture standards from this repository
4. Add a local `WRITING_RULES.md` containing the relevant user-facing writing standards from `writing-rules/`
5. Add or maintain a concise project `README.md` describing the project, its structure, setup, and important project-specific decisions
6. Write these project documents in English by default
7. Keep the local copies usable without requiring the central repository to be fetched during every task

Do not copy irrelevant standards or project-specific examples into a new project. Adapt only what is necessary while preserving the meaning of shared rules.

## Development

Follow the shared workflow in `project-workflow/development.md`, the architecture guidance in `project-workflow/architecture.md`, and the communication guidance in `project-workflow/communication.md`.

Before finishing a task, summarize what changed, what was checked, and any remaining limitations. Never report a test, build, deployment, or other verification as successful unless it was actually run and its result observed.
