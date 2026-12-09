# Local standards and shared inheritance

This document defines how projects should use Project Standards without copying the entire standards repository.

## 1. Shared standards are the canonical baseline

The Project Standards repository is the canonical source for shared principles and workflows. A project should select only the standards relevant to its purpose, audience, architecture, and actual needs.

Projects do not need to copy every shared document or reproduce the full directory tree.

## 2. Local standards extend the shared structure

When a project needs project-specific guidance for a topic that already has a shared standard, its local document should use the same relative path and filename as the shared document whenever practical.

For example:

```text
Project Standards:
writing-rules/
  principles/
    typography.md
    interface-minimalism.md

Project repository:
writing-rules/
  principles/
    typography.md
```

The local structure is a selective mirror, not a required full copy of the shared repository. Create a local counterpart only when it adds useful project-specific guidance.

## 3. Link every local counterpart to its shared source

Each local standard that extends or overrides a shared standard must include a direct link to the corresponding shared document near the beginning of the file.

The local document should explain that it supplements the shared source and contains only project-specific additions, clarifications, or explicit exceptions. Avoid copying the full shared standard into the local file.

This link makes the source relationship visible even when an agent opens the local document directly.

## 4. Agent loading and precedence

The project's local `AGENTS.md` must explain the inheritance workflow. When working on a topic:

1. Read the relevant local standard if one exists.
2. Read the corresponding shared standard linked from that local file, or locate it in the Project Standards repository if no local counterpart exists.
3. Apply the shared standard together with the local additions.
4. Treat local standards as project-specific extensions, not silent replacements of shared principles.
5. Follow an explicit local exception only when it is clearly documented and authorized for that project.

A link alone does not guarantee that an agent has read the shared source. The local `AGENTS.md` must instruct agents to consult it, and agents must actually open the relevant source before making decisions governed by it.

## 5. Three local-standard states

A project may use a shared standard in one of three ways:

- **Inherited:** no local counterpart exists; the shared standard applies directly.
- **Extended:** a local counterpart adds project-specific details while retaining the shared baseline.
- **Overridden:** a local counterpart documents an intentional, authorized exception to a shared principle.

Do not create empty local files merely to represent inherited standards. Document exceptions clearly and narrowly.

## 6. Maintenance

When a shared standard changes, review projects with local counterparts to determine whether their extensions or exceptions remain compatible. Do not overwrite local files automatically; reconcile changes while preserving valid project-specific requirements.

Keep one canonical source for each shared rule. Use links rather than duplicating shared text wherever possible.
