# Architecture and data design

This guide defines project-independent principles for designing code that can be understood, tested, and extended. Apply them in proportion to the project's size and complexity. Do not introduce abstractions solely to satisfy this guide.

## Module boundaries and contracts

- Give each module a clear responsibility and keep unrelated concerns separate
- Define the public inputs, outputs, and side effects of modules; avoid relying on undocumented internal details
- Keep domain rules independent of user interfaces, storage providers, and external APIs where practical
- Put orchestration in application-level services or use cases rather than scattering the same workflow across interface handlers
- Keep presentation code responsible for displaying information and collecting input, not owning domain rules
- Prefer explicit data contracts over implicit assumptions about object shape

## Extensibility

- Before adding a new type, category, provider, workflow, or other repeatable variant, inspect how existing variants are implemented
- When a feature is expected to gain variants, prefer a clear registration or configuration mechanism over repeated hard-coded conditionals
- Keep shared workflows generic and let registered implementations provide their own behavior and metadata where appropriate
- Adding a new variant should require a focused implementation and registration, not edits across every consumer of that variant
- Define and validate the contract that each registered implementation must satisfy
- Do not build registries, plugin systems, or generic frameworks for a small fixed set of cases when straightforward code is clearer
- Document the steps required to add a new variant in the project's developer documentation

## Dependencies and side effects

- Keep external services, storage, clocks, messaging APIs, and other side effects at clear boundaries
- Pass dependencies into modules or handlers when doing so improves isolation, testing, or reuse
- Prefer dependency injection for application logic that must be tested without real external services
- Avoid unnecessary dependency containers or abstraction layers for simple projects
- Make side effects visible in function names, contracts, or surrounding documentation

## Data contracts and compatibility

- Inspect existing stored data and all relevant readers and writers before changing a persisted data structure
- Preserve compatibility with existing records and formats unless a deliberate migration is part of the task
- When a format change is necessary, define how existing data will be migrated or continue to be read
- Make migrations explicit, scoped, and safe to run; avoid destructive rewrites without a verified recovery plan
- Preserve fields that a module does not own when reading and writing extensible or partially known objects
- Validate external input and persisted data at appropriate boundaries; do not assume that stored data is always valid
- Keep serialization and storage-specific representations separate from domain behavior where practical
- Test both new-format behavior and relevant legacy-format behavior when compatibility matters

## Project-specific extension guide

Projects with meaningful extension points should document:
- what can be extended (for example, task types, content types, providers, or workflows)
- the contract a new implementation must satisfy
- where and how it is registered or configured
- which shared components discover and consume it
- how its data is stored and validated
- which tests and documentation must be updated

Keep this guide specific to the actual project. Do not copy examples that do not apply.
