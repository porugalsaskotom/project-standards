# Project Standards

A shared, adaptable baseline for creating, organizing, and developing projects with AI agents.

This repository is the central source of shared standards. It is not a fixed template that every project must copy in full. Select and adapt standards according to the actual purpose, structure, audience, and technical needs of each project.

## How to use Project Standards

When starting a project, provide its concept and, if it already exists, its GitHub repository URL. The AI agent should:

1. Clarify any essential missing information
2. Inspect the existing repository when a URL is available
3. Read `AGENTS.md` and follow the project initialization guide
4. Select only the standards relevant to the project
5. Explain the selection and propose a suitable project structure and local instructions
6. Create or modify files according to the agreed plan

The project initialization process is described in [Project initialization and standard selection](project-setup/selection-guide.md).

## Documents

### Entry points and setup

- `AGENTS.md` - primary instructions for AI agents, including how to start a project and apply this repository
- `project-setup/selection-guide.md` - explains how to understand a project, select applicable standards, and prepare its local instructions
- `project-setup/local-standards.md` - defines how local project standards inherit from and extend shared standards

### Project workflow

- `project-workflow/communication.md` - how agents communicate and collaborate with the user
- `project-workflow/development.md` - the general workflow for inspecting and changing code, with verification performed only when requested
- `project-workflow/architecture.md` - module boundaries, extensibility, dependencies, data contracts, and compatibility

### Writing rules

- `writing-rules/principles/typography.md` - default preferences for user-facing text: lowercase, paragraph-ending punctuation, and hyphens instead of long dashes
- `writing-rules/principles/interface-minimalism.md` - avoid redundant interface text and use context-aware labels
- `writing-rules/workflow/interface-copy.md` - how to organize, add, reuse, and review user-facing interface text

## Shared principles

- Apply these standards when the user asks to use or follow **Project Standards**
- Russian is the default language for communication, project documentation, and user-facing product content unless the user or the project's target audience requires another language
- Prefer clear, precise, unambiguous, and actionable instructions
- Keep documentation concise but complete, with a clear source of truth for each rule
- Apply user-facing writing principles by default when relevant, unless the user requests or approves an exception
- Keep project-specific instructions focused on genuine project needs
- Do not impose standards or create files that do not help the project

## Applying standards to individual projects

A project may combine several characteristics: for example, a web application may also include a backend, external integrations, data processing, and a user interface. Select standards by relevant characteristics and actual needs, not by forcing the project into one exclusive category.

Some principles, such as clear communication and useful documentation, are broadly applicable. More specialized guidance - such as software architecture, development workflow, interface minimalism, typography, or interface-copy organization - should be applied when the project has the corresponding concerns.

Local project instructions should contain the rules an agent needs to work reliably in that repository. They do not need to reproduce every document in this repository. Follow the [local standards and shared inheritance guide](project-setup/local-standards.md): create selective local counterparts using the same relative paths and filenames as their shared sources when useful, link each counterpart to its shared source, and keep local content focused on project-specific additions and explicit exceptions. A local `AGENTS.md` must instruct agents to read both the local counterpart and its shared source.

## Project-specific exceptions

Projects may add requirements that are specific to their architecture, stack, product, or audience. Document explicit exceptions in the project's local instructions. Do not silently override shared defaults.

## Connected projects

- [Daily Telegram Bot](https://github.com/porugalsaskotom/daily-telegram-bot)
- [Finally Normal Tests](https://github.com/porugalsaskotom/finally-normal-tests)

These projects were early examples of local agent instructions and writing rules. Their project-specific documentation should not automatically be treated as universal standards.
