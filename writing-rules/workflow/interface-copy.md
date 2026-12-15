# Interface copy workflow

Use this workflow when changing text displayed by a website, application, bot, or other software product.

The goal is to keep user-facing text consistent and easy to maintain, without coupling copy unnecessarily to application behavior.

## 1. Keep a clear source of truth

- By default, store user-facing strings in a dedicated copy, messages, or localization file/module
- Keep one clear source of truth for each set of product strings
- Choose a format and location that fit the project's stack and existing architecture
- Avoid scattering user-facing prose across unrelated implementation files

A string may remain near its UI component when that is the established and simplest architecture, provided there is still a clear, maintainable source of truth and no unnecessary duplication. Do not introduce an extra abstraction or localization framework solely to satisfy this guideline.

Technical identifiers, internal enum values, API fields, and protocol-defined strings are not user-facing copy and may remain where the implementation requires them.

## 2. Reuse consistent wording

- Check the existing copy source before adding a string
- Reuse established terms for the same action or concept
- Keep internal identifiers separate from user-facing labels unless they are intentionally part of the product
- Group related strings by feature, screen, or domain when this improves maintainability

## 3. Apply writing principles

- Follow the shared [typography rules](../principles/typography.md)
- Follow [contextual minimalism](../principles/interface-minimalism.md)
- Respect documented project terminology and approved exceptions

These documents define how copy should read and how concise it should be. This workflow defines how it should be organized and maintained.

## 4. Review affected copy

When an interface change adds or modifies visible text:

- Update the appropriate source of truth
- Check terminology for consistency with existing interface text
- Review the affected labels, buttons, prompts, errors, empty states, confirmations, and notifications
- Check the result against the project's language and writing conventions

Do not create or run automated copy checks unless the user explicitly asks for tests or validation.

## 5. Project-specific organization

Projects may choose different names and structures for their copy source, for example:

- `src/presentation/copy.js`
- `src/i18n/ru.json`
- `locales/ru/messages.json`

These are examples, not required paths. For multilingual products, use a deliberate localization structure and define the default language.
