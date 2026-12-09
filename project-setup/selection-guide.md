# Project initialization and standard selection

This guide defines how to start a project using Project Standards and how to choose the local instructions it actually needs.

The goal is to give each project a useful, coherent set of standards - not to copy every document from this repository into every new repository.

## 1. Confirm the essential starting information

Before planning the project, establish two things:

- **Project concept:** what the user wants to create, its purpose, and the main problem or need it should address
- **Repository:** the GitHub repository URL, if a repository already exists

If the project concept is missing or too vague to guide the work, ask the user what they want to create and what it should do. Do not invent a project concept or proceed on an unsupported guess.

If no repository URL or repository context is available, ask whether a GitHub repository already exists. If it does, ask for its link. If it does not, continue with conceptual planning and proposed structure without assuming a repository exists.

Do not ask the user to repeat information already provided. When a repository is available, inspect it to establish its current state, purpose, structure, technology, and existing conventions.

Other details - such as target audience, platform, stack, data storage, integrations, or deployment - should be clarified only when they materially affect the proposed architecture or standards. Do not turn project initialization into an unnecessary questionnaire.

## 2. Understand the project before selecting standards

Build a practical understanding of:

- what the project is intended to do
- who will use or maintain it
- what its main components and workflows are
- whether it contains software, documentation, research materials, datasets, content, or a combination
- whether it has a user interface, persistent data, external integrations, or meaningful extension points
- what already exists in the repository, if available

Treat project characteristics as overlapping dimensions, not mutually exclusive categories. For example, a web application may need guidance for its frontend, backend, data model, integrations, and user-facing text at the same time.

Do not assume a technology or architectural requirement that the user has not stated and the repository does not establish. Mark important assumptions and ask about them when they would materially change the design.

## 3. Select applicable standards

Use the standards in this repository as a source of guidance. Select them according to the project's actual needs.

### Broadly applicable principles

Most projects benefit from:

- clear communication with the user
- concise, useful, and maintainable documentation
- clear instructions for AI agents when agents will work in the repository
- consistency between project decisions and its documentation

These principles do not require a separate file for each topic. Put them in the local `AGENTS.md` or the relevant existing document when that is sufficient.

### Conditional standards

Apply specialized standards only when the project has the corresponding concerns:

| Project concern | Relevant guidance |
| --- | --- |
| Software with multiple modules, meaningful data flows, or extension points | `project-workflow/architecture.md` |
| Ongoing software development, code changes, tests, builds, or releases | `project-workflow/development.md` |
| Website, application, bot, or another product with user-facing text | `writing-rules/principles/typography.md`, if its conventions fit the product |
| Interface with navigation, controls, labels, or repeated information | `writing-rules/principles/interface-minimalism.md` |
| Project with external services, APIs, or integrations | Relevant architecture and development guidance, adapted to the integration |
| Research archive, knowledge base, or source collection | Define project-specific rules for sources, metadata, organization, and traceability when needed |
| Reusable skills, prompts, templates, or instruction libraries | Define project-specific rules for structure, naming, composition, and reuse when needed |
| Structured content or datasets | Define project-specific schemas, validation, compatibility, and change rules when needed |

This table is a guide, not a rigid classification. A project may need several rows, only part of a row, or other project-specific guidance.

Do not apply software architecture or development rules to a purely documentary project unless it has a real need for them. Likewise, do not apply interface or typography rules to a project that has no user-facing interface or content.

## 4. Choose the local instruction structure

Use the smallest set of files that gives agents and maintainers the guidance they need.

Typical starting points:

- `README.md` - describe the project's purpose, how to use or run it, and its important structure
- `AGENTS.md` - explain how agents should work in this repository, which local instructions apply, and any essential project-specific constraints

Add separate documents only when they have a clear purpose. Examples include:

- `ARCHITECTURE.md` for substantial architecture decisions and system boundaries
- `DEVELOPMENT.md` for project-specific development, testing, and release procedures
- domain-specific guides for data formats, content types, research methods, integrations, or extension points

These are examples, not mandatory filenames. Follow existing repository conventions where they are clear.

Do not automatically create `PROJECT_WORKFLOW.md`, `WRITING_RULES.md`, or other standard documents in every project. Do not create empty or redundant files just to match a template.

When useful, local instructions may summarize or adapt shared standards. Preserve their meaning, avoid unnecessary duplication, and keep the local repository understandable without requiring the agent to rediscover the entire central repository on every task.

## 5. Prepare local standards and inheritance

When a project needs local guidance for a topic covered by a shared standard, follow [Local standards and shared inheritance](local-standards.md).

- Use the same relative path and filename as the shared document when practical
- Include a direct link to the shared source near the beginning of each local counterpart
- Keep local content focused on project-specific additions, clarifications, and explicit exceptions
- Do not create empty files or copy the entire shared standards structure
- Ensure the project's local `AGENTS.md` tells agents to read both the local counterpart and its shared source
- If no local counterpart is needed, apply the relevant shared standard directly

## 6. Explain the selection before making changes

Once the project is sufficiently understood and the relevant standards have been reviewed, briefly confirm the plan with the user before creating files or starting implementation.

The confirmation should state:

1. **Project understanding:** a concise description of what the project is and what it is intended to do
2. **Selected standards:** which shared standards will be used
3. **Reasoning:** why those standards are relevant and which standards are not needed
4. **Local structure:** the proposed repository structure and any local instruction files to add or update
5. **Open questions:** only decisions that genuinely need the user's input

For example:

> I understand that this project is a research archive for collecting sources, notes, and findings. I suggest using the communication and documentation principles as the baseline, with project-specific guidance for source metadata and research organization. Software architecture, code development, and interface standards are not currently relevant. I propose a concise README and AGENTS.md, plus a research organization guide if its rules need to be maintained separately.

For a software project, identify the applicable architecture and development guidance, and include interface or writing standards only if the product has those concerns.

Do not claim that a standard has been applied until its relevant guidance has actually been reviewed and incorporated into the plan.

## 7. Proceed according to the agreed workflow

Use the shared [Development workflow](../project-workflow/development.md) for repository changes. By default, work directly on the repository's default branch (usually `main` or `master`), commit changes there, and do not create feature branches or pull requests. Use another Git workflow only when the user explicitly requests it.

After the user approves the plan, create or update the proposed files in the repository if access and permissions allow.

If the user explicitly asks to proceed without a separate planning approval, follow that instruction while still clarifying essential missing information and explaining consequential assumptions.

When working in an existing repository:

- preserve its established conventions where practical
- inspect and update existing files rather than creating duplicates
- avoid unrelated restructuring
- keep documentation consistent with the actual implementation

At completion, summarize what was created or changed, what was checked, and any remaining limitations.
