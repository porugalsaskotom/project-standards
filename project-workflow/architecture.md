# Architecture and data design

Use these principles when a project has meaningful modules, data flows, integrations, or extension points. Apply them in proportion to the project's size. Do not add abstractions just to satisfy this guide.

## Module boundaries and contracts

- Give each module a clear responsibility and keep unrelated concerns separate
- Define public inputs, outputs, and side effects; avoid undocumented dependencies on internal details
- Keep domain rules independent of user interfaces, storage providers, and external APIs where practical
- Put workflow orchestration in application-level services or use cases, not in scattered interface handlers
- Keep presentation code focused on displaying information and collecting input, not owning domain rules
- Prefer explicit data contracts over assumptions about object shape

## Extensibility

- Before adding a repeatable variant, inspect how existing variants are implemented
- Build a registration or configuration mechanism only when the feature is reasonably expected to gain variants
- Keep shared workflows reusable while allowing each variant to provide its own behavior and metadata
- Define the contract a registered implementation must satisfy
- Do not build registries, plugin systems, or generic frameworks for a small fixed set of cases when straightforward code is clearer
- Document how to add a variant when extension is an intended project capability

Start with the simplest design that meets current requirements. Do not build for hypothetical future scenarios without a concrete reason.

## Dependencies and side effects

- Keep external services, storage, clocks, messaging APIs, and other side effects at clear boundaries
- Pass dependencies into modules when this materially improves isolation, reuse, or maintainability
- Avoid dependency injection frameworks and extra abstraction layers in simple projects
- Make side effects visible in function names, contracts, or surrounding documentation

## Data contracts and compatibility

- Inspect persisted data and all relevant readers and writers before changing a data structure
- Preserve compatibility with existing records and formats unless a deliberate migration is part of the task
- If a format change is necessary, define how existing data will be migrated or remain readable
- Make migrations explicit and scoped; avoid destructive rewrites without a recovery plan
- Preserve fields a module does not own when updating extensible or partially known objects
- Validate external input and persisted data at appropriate boundaries
- Keep storage-specific representations separate from domain behavior where practical

## Project-specific guidance

When a project has meaningful extension points or non-trivial data contracts, document only the details maintainers need: supported variants, their contracts, registration points, data representation, validation, and compatibility requirements.
