# Project creation workflow

Use this workflow whenever the user asks to create, start, initialize, or set up a new project using Project Standards. The user does not need to name this workflow: the root [README](../README.md) and [AGENTS.md](../AGENTS.md) route project-creation requests here.

Project Standards is the canonical baseline. Do not choose an external project as the default template or source of requirements. Connected projects are examples of local standards only; use their product or implementation decisions only when the user explicitly asks.

## 1. Read the entry points

Read the root `AGENTS.md` and this workflow. Then follow [Project initialization and standard selection](selection-guide.md) to understand the request, inspect an existing target repository, choose applicable shared standards, and choose the smallest useful project structure.

Read the relevant shared standards before making decisions they govern. Do not ask the user to repeat information already present in their request or available in the target repository.

For a Telegram bot hosted on Cloudflare Workers, include the shared logging and diagnosis standard during initialization. Enable persistent Cloudflare invocation logs and implement the minimal structured update lifecycle events as part of the initial project setup, not as later optional hardening.

## 2. Separate known requirements from open decisions

Maintain three groups while preparing the project:

- **Established by the user or repository:** treat these as requirements and preserve them.
- **Defined by Project Standards:** apply them directly; do not ask the user to approve or restate them.
- **Unresolved and material:** ask only when the answer changes product behavior, architecture, security, cost, or another consequential choice.

Do not silently turn an assumption into a requirement. For routine, low-impact choices, use a clear default allowed by Project Standards and proceed when the user's request authorizes the work. If a choice remains genuinely unresolved, continue independent work and pause only the dependent part.

## 3. Present the project agreement

Before implementation, briefly state:

1. What the project is and what the user has already decided
2. Which shared standards apply and why
3. Which standards do not apply
4. Which project-specific documents or structure are needed
5. Only the unresolved decisions that materially block the work

Keep this concise. Do not create a questionnaire from decisions already established by the user or the shared standards. If the user asks to proceed without separate planning approval, do so while making consequential assumptions clear.

## 4. Initialize the project

Use the smallest structure that captures the real project:

- Create or update `README.md` with purpose, confirmed scope, and essential setup or usage as it becomes known.
- Create or update `AGENTS.md` as the local entry point. It must link to the applicable shared documents and explain which local counterparts apply. Tell agents to read the shared source and relevant local counterpart before working on that topic.
- Inherit shared guidance by linking to it. Do not copy the Project Standards repository or repeat shared rules in local files.
- Add a local counterpart only for confirmed project-specific constraints, contracts, or exceptions that maintainers need. Link it to its shared source near the beginning.
- Add architecture, development, interface-copy, or other documents only when they have a clear purpose. Do not create empty files or speculative framework code.

For an existing repository, inspect and preserve its current structure and conventions unless an agreed change requires otherwise. Do not overwrite or duplicate existing project instructions.

## 5. Continue with the development workflow

After the project agreement and initialization, follow the shared [Development workflow](../project-workflow/development.md) for implementation, documentation, verification, Git, and delivery. Apply more specific shared standards selected in the initialization guide.

A project-creation request does not authorize deployment, publication, destructive changes, or production-data changes unless the user explicitly authorizes them.
