# Interface copy workflow

Use this workflow for websites, applications, bots, and other software products that display text to users.

The goal is to keep user-facing text consistent, easy to review, and separate from application behavior.

## 1. Use a dedicated source for user-facing text

- By default, keep user-facing strings in a dedicated copy, messages, or localization file/module
- Treat that file/module as the single source of truth for visible product text
- Choose a suitable format and location for the project's stack and existing architecture; examples include a JavaScript/TypeScript module, JSON resource, or localization catalog
- Do not place user-facing prose directly in application logic, event handlers, route handlers, UI rendering code, or other general code files
- Keep technical identifiers, internal enum values, API payload fields, and protocol-defined strings in the code where they belong; this rule concerns text intended for people using the product
- Do not introduce a localization framework or dependency solely to satisfy this rule when a simple dedicated file is sufficient

## 2. Reuse and maintain consistent terminology

- Before adding a string, inspect the existing copy source and reuse an established term when it describes the same action or concept
- Use the same wording for the same action across menus, buttons, prompts, notifications, errors, and confirmations
- Keep internal command names and identifiers separate from their user-facing labels and descriptions
- Do not expose technical identifiers to users unless they are intentionally part of the product experience
- Keep related text together and organize it by feature, screen, or domain when that makes it easier to maintain

## 3. Follow the project's language and writing rules

- Use Russian by default unless the user or the product's intended audience requires another language
- Follow the shared [typography rules](../principles/typography.md)
- Follow [contextual minimalism](../principles/interface-minimalism.md)
- Apply documented project-specific terminology and style conventions without silently overriding shared defaults

## 4. Review copy when changing the interface

Before completing an interface change:

- Check whether the change adds or modifies any user-visible text
- Add or update those strings in the dedicated copy source rather than embedding them in implementation files
- Check that existing wording is reused consistently
- Review labels, buttons, menus, prompts, errors, empty states, confirmations, and notifications affected by the change
- Check the final user-facing text against the project's language, typography, and terminology rules
- Do not create or run automated copy checks unless the user explicitly asks for tests or validation

## 5. Project-specific organization

Projects may choose different names and structures for their copy source. Examples include:

- `src/presentation/copy.js`
- `src/i18n/ru.json`
- `locales/ru/messages.json`

These are examples, not required paths. Use one clear source of truth and avoid splitting strings across multiple files without a concrete need.

For projects supporting multiple languages, keep translations in a deliberate localization structure and define which language is the default. Do not mix translated user-facing copy with technical identifiers or application logic.
