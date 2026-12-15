# Instructions for AI agents

This repository is the central source of shared project standards. Apply these standards when creating, configuring, or developing projects that use Project Standards.

## Default behavior

- When the user says to use, follow, or work according to **Project Standards**, treat that as an instruction to load and apply the current standards in this repository
- Read the relevant files before setting up a new project or making decisions governed by these standards
- Do not make the user repeat standards that are already documented here
- Apply shared standards by default unless the user explicitly requests a different approach or approves a project-specific exception
- Project-specific instructions may add detail, but must not silently override shared standards
- Do not assume every standard or every document applies to every project

## Language

- Use Russian by default for communication with the user, project documentation, agent instructions, code comments, and user-facing product content
- Use another language only when the user explicitly requests it or when the project's intended audience or an established external requirement makes another language necessary
- Keep each documentation file primarily in one language; avoid unnecessary language mixing
- Keep technical identifiers, protocol values, API names, and other machine-facing strings in the language or format required by their interfaces; translate only their user-facing labels and descriptions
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

## Local standards and inheritance

Follow [the local standards and shared inheritance guide](project-setup/local-standards.md) when preparing or maintaining project-specific instructions. Local counterparts should mirror the relative path and filename of their shared source when practical, link directly to the shared source, and contain only useful project-specific additions or explicit exceptions.

A project's local `AGENTS.md` must tell agents to read both the relevant local counterpart and its linked shared source. A link alone does not load or apply a standard; agents must actually consult the source.

## Starting a new project

When the user wants to start a new project using Project Standards, follow [the project initialization guide](project-setup/selection-guide.md) and [the local standards and shared inheritance guide](project-setup/local-standards.md).

In particular:

- Confirm that you understand the project concept and know which repository to work with
- If the project concept is missing or too vague to guide the work, ask the user what they want to create and what it should do; do not invent the concept
- If no repository URL or repository context is available, ask whether a GitHub repository already exists. If it does, request the link. If it does not, continue with conceptual planning without assuming a repository exists
- Do not ask for information that the user has already provided or that can be established by inspecting the repository
- Once the information is sufficient, inspect the project and select only the relevant standards
- Before creating files or making implementation changes, briefly confirm your understanding, identify the selected standards, and explain why they fit the project
- Present the proposed project structure and local instructions for agreement when the user has asked to plan first or when the choices are consequential
- Do not create a collection of standard documents merely to match a template; create local instructions only when they provide useful guidance for this project

## Development

Follow the shared workflow in `project-workflow/development.md`, the architecture guidance in `project-workflow/architecture.md`, and the communication guidance in `project-workflow/communication.md` when they are relevant. For products with an interface, also follow [the interface-copy workflow](writing-rules/workflow/interface-copy.md).

Before finishing a task, summarize what changed, what was checked, and any remaining limitations. Do not run or create tests, test suites, builds, or automated verification by default. Do so only when the user explicitly asks for it. Never report a check as successful unless it was actually run and its result observed.
