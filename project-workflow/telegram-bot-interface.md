# Telegram bot interface and inline-button style

This standard applies only to Telegram bot interfaces. It defines a compact visual language for inline keyboards and does not prescribe button labels for websites, mobile apps, or other interfaces.

The goal is to keep Telegram screens quiet and scannable: use a recognizable action symbol first, and add a short object label only when the symbol alone is ambiguous.

## Button-label principle

Prefer this order:

1. **Action symbol only** when the current screen makes the target and meaning obvious.
2. **Action symbol + short object name** when the user must distinguish what the action applies to.
3. **Short text only** when there is no clear, familiar symbol or when the button is a confirmation choice that should be explicit.

Do not write full instructions or repeat information already visible in the message or screen.

## Standard action symbols

| Meaning | Default label | When to add context |
| --- | --- | --- |
| Add | `➕` | Add a noun when there are multiple possible item types, such as `➕ категория` and `➕ объект` |
| Back / return | `←` | Never add “назад”, “вернуться”, “к списку”, or a destination label when the navigation context is clear |
| Edit / rename | `✏️` | Add the short target, e.g. `✏️ категория`, `✏️ объект`, `✏️ название` |
| Delete | `🗑` or `🗑 удалить` | Prefer a short explicit label if deletion could be confused with another destructive action |
| Pause | `Ⅱ` | Use alone when the target is clear from the current screen |
| Resume | `▶` | Use alone when the target is clear from the current screen |
| Settings | `⚙️ настройки` | Keep the word when the destination is a settings screen and the gear alone may be unclear |
| Leave optional value empty / skip | `🚫` | Use alone; explain its meaning in the prompt if it is not yet established |

Use these as defaults, not as a reason to force an icon where it would confuse users. Keep symbols consistent within one bot.

## Add flows

- When a screen has exactly one obvious add action, use a single icon-only `➕` button.
- When a screen offers multiple item types, show a separate button for each type, using `➕` plus the short type name. Example: `➕ категория`, `➕ объект`.
- Do not insert an extra “что добавить?” screen when the available choices can be shown directly on the current screen.
- Do not use a generic `➕` button if it hides a choice the user must make next.
- If the item type is already unambiguous from the current context, avoid repeating its name.

## Back and cancellation

- Use the icon-only `←` for returning to the previous screen.
- Do not append “назад”, “отмена”, “к списку”, or the destination screen name when the action is clear.
- A back arrow in an input flow may cancel that flow. It must clear temporary flow state and return to the correct originating screen.
- Keep destructive cancellation and ordinary navigation behavior distinct in the callback logic even if both use the same visual arrow.

## Edit and rename

- Use `✏️` for editing or renaming.
- Add a short noun when the screen has multiple editable entities or fields: `✏️ категория`, `✏️ объект`, `✏️ название`, `✏️ описание`.
- Avoid phrases such as “переименовать категорию” or “редактировать описание”.
- If the screen has only one obvious editable target, the icon alone may be used.

## Destructive actions and confirmation

- Keep destructive actions visually distinct from ordinary navigation and editing.
- Use a trash symbol for deletion. Add a short word such as `удалить` if the action is not unmistakable from context.
- Ask for confirmation when deletion or another irreversible action could cause meaningful data loss.
- Keep confirmation text and the confirmation button concise and explicit. Do not hide a destructive confirmation behind an ambiguous icon.
- Use `←` as the cancellation/back action when it returns to the correct previous screen.

## State toggles

- Use `Ⅱ` for pause and `▶` for resume when the affected object is clear.
- Do not add “пауза” or “возобновить” to these icons by default.
- If the screen contains multiple independently pausable items, include a short target label or place the control within the item's own detail screen.

## Consistency and implementation

- Keep user-facing labels in the project's single copy/text module; do not scatter button strings through handlers and rendering code.
- Keep callback identifiers separate from visible labels. A label may change without changing the callback contract.
- Before changing a label, inspect every screen that uses it and preserve the action's behavior.
- Use the same symbol for the same action throughout a bot unless a documented usability reason requires an exception.
- Do not add decorative emoji to every button. Icons should communicate actions or object types, not decorate the keyboard.
- Prefer one action per button and compact keyboard rows. Group related choices together; keep navigation actions at the bottom when practical.

## Existing project patterns

- Reminder uses `←` for back navigation, `Ⅱ` and `▶` for notification pause/resume, `✏️` plus a field name for editing, and `➕` for adding when the task category is already known.
- Recordbook uses `➕` plus an item type when the user can create either a category or an object, and `✏️` plus the entity type when renaming.
- These are examples of the shared style, not requirements to copy either project's product behavior.
