# Project initialization and standard selection

This guide is the standard-selection step in the mandatory [Project creation workflow](creation-workflow.md). Use it to understand a project and select only the shared standards it needs. The goal is a coherent set of useful instructions, not a copy of this repository.

## 1. Confirm the essentials

Establish:

- **Project concept:** what the user wants to create, its purpose, and the need it addresses
- **Repository:** the GitHub URL, if a repository already exists

If the concept is too vague to guide the work, ask what the user wants to create and what it should do. If repository context is missing, ask whether a repository exists. Do not invent either.

Do not ask for information already provided or available by inspecting the repository. Clarify other details - such as audience, platform, stack, storage, integrations, or deployment - only when they materially affect the design or standards.

## 2. Understand the project

Inspect the available repository and identify:

- its purpose, users, and main workflows
- its existing structure, technology, and conventions
- whether it contains software, documentation, research, datasets, or a combination
- whether it has an interface, persistent data, integrations, or extension points

Treat these as overlapping characteristics, not exclusive project categories. Do not assume requirements that neither the user nor repository establishes. Ask about assumptions only when they could materially change the design.

## 3. Select relevant standards

Use the following as a guide, not a rigid classification:

| Project concern | Relevant guidance |
| --- | --- |
| Ongoing software development | `project-workflow/development.md` |
| Multiple modules, meaningful data flows, or extension points | `project-workflow/architecture.md` |
| Communication and collaboration with the user | `project-workflow/communication.md` |
| User-facing interface text | `writing-rules/principles/typography.md` and `writing-rules/workflow/interface-copy.md` |
| Navigation, controls, labels, or repeated interface information | `writing-rules/principles/interface-minimalism.md` |
| External services, APIs, or integrations | Relevant architecture and development guidance |
| Telegram Bot API updates, callback queries, or multi-step chat flows | `project-workflow/telegram-bots.md` |
| Telegram inline keyboards and button labels | `project-workflow/telegram-bot-interface.md` |
| Telegram bot hosted on Cloudflare Workers with GitHub auto-deploy | `project-workflow/telegram-bot-cloudflare.md`; use `project-setup/telegram-bot-cloudflare-setup.md` when guiding the owner through setup |
| Telegram bot logging on Cloudflare Workers | `project-workflow/telegram-bot-logging.md` - mandatory by default; enable persistent invocation logs and add minimal structured update start/completion/error events during project initialization |
| Cloudflare Workers deployment | `project-workflow/cloudflare-workers.md` when that platform and deployment pattern are selected |
| Research archives, knowledge bases, datasets, reusable prompts, skills, or templates | Project-specific guidance when it provides practical value |

A project may need several standards or only part of one. Do not apply software or interface guidance to a project that has no corresponding concerns.

## 4. Choose the local structure

Use the smallest set of files that gives agents and maintainers the guidance they need.

Typical starting points:

- `README.md` - purpose, usage, and important structure
- `AGENTS.md` - agent workflow, applicable local instructions, and essential project constraints

Add architecture, development, or domain-specific documents only when they have a clear purpose. Follow existing repository conventions where practical. Do not create empty files or documents merely to match a template.

For products with user-facing text, use a dedicated copy or localization source as the single source of truth. Choose its format and location to fit the project's stack.

## 5. Apply shared and local standards

Follow [Local standards and shared inheritance](local-standards.md). Create local counterparts only when they add useful project-specific guidance. Keep shared rules in their canonical source and document local additions or explicit exceptions separately.

## 6. Agree on consequential choices

Before implementation, briefly explain:

1. Your understanding of the project
2. Which standards apply and why
3. Which standards are unnecessary
4. Any proposed local instruction files or structural changes
5. Decisions that genuinely need the user's input

Do not turn this into a long questionnaire. For routine, low-impact choices, use a reasonable default and proceed when authorized.

## 7. Proceed

Use the shared [Development workflow](../project-workflow/development.md) for repository changes.

After agreement, preserve established conventions, update existing files rather than creating duplicates, avoid unrelated restructuring, and keep documentation consistent with the implementation. If the user asks to proceed without separate planning approval, do so while making consequential assumptions clear.
