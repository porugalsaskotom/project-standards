# Local standards and shared inheritance

This document defines how projects use Project Standards without copying the entire repository.

## 1. Shared standards are the baseline

Project Standards is the canonical source for shared principles and workflows. Select only the documents relevant to a project's purpose, audience, architecture, and actual needs.

A project does not need to copy every shared document or reproduce the full directory tree.

## 2. Local standards extend the shared structure

When a project needs topic-specific guidance, use the same relative path and filename as the shared document whenever practical.

For example:

```text
Shared:
writing-rules/principles/typography.md

Project:
writing-rules/principles/typography.md
```

The local structure is a selective mirror. Create a local counterpart only when it adds useful project-specific guidance.

## 3. Link local counterparts to their shared source

Each local standard that extends or makes an exception to a shared standard must link to the corresponding shared document near the beginning.

Keep the local document focused on project-specific additions, clarifications, or exceptions. Do not copy the full shared standard into it.

## 4. Loading and applying standards

When working on a topic:

1. Read the relevant local standard, if one exists.
2. Read the corresponding shared standard linked from it. If there is no local counterpart, locate and read the shared standard directly.
3. Apply the shared standard together with valid local additions and exceptions.

A link alone does not mean the shared source has been read. Project instructions must tell agents to consult it, and agents must actually open the relevant document before making decisions governed by it.

## 5. Precedence and exceptions

Resolve conflicts in this order:

1. **Current user instruction:** an explicit instruction for the current task takes precedence for that task.
2. **Authorized project exception:** a clearly documented project-specific exception applies within that project.
3. **Shared standard:** otherwise, the shared standard is the default.

A local document does not automatically override a shared standard. An exception must be explicit, documented, and authorized by the user. Agents must not invent or infer exceptions.

## 6. Local-standard states

A project may:

- **Inherit** a shared standard directly when no local counterpart is needed
- **Extend** it with project-specific details while retaining the shared baseline
- **Override** a specific part through a documented, authorized exception

Do not create empty local files merely to represent inherited standards. Keep exceptions narrow and explain what they change.

## 7. Maintenance

When a shared standard changes, review relevant local counterparts for compatibility. Reconcile changes while preserving valid project-specific requirements; do not overwrite local files automatically.

Keep one canonical source for each shared rule. Prefer links over duplicated text.
