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
| Back / return / cancel flow | `←` | Never add “назад”, “вернуться”, “отмена”, or a destination label when the navigation context is clear |
| Edit / rename | `✏️` | Add the short target, e.g. `✏️ категория`, `✏️ объект`, `✏️ название` |
| Delete | `🗑` or `🗑 удалить` | Prefer a short explicit label if deletion could be confused with another destructive action |
| Pause | `Ⅱ` | Use alone when the target is clear from the current screen |
| Resume | `▶` | Use alone when the target is clear from the current screen |
| Settings | `⚙️ настройки` | Keep the word when the destination is a settings screen and the gear alone may be unclear |
| Leave optional value empty / skip | `🚫` | Use alone; explain its meaning in the prompt if it is not yet established |

Use these as defaults, not as a reason to force an icon where it would confuse users. Keep symbols consistent within one bot.

## List screens and adding items

Use one consistent pattern for every screen that presents a list of items the user can add to:

- The list and its add button belong to the same message and the same inline keyboard.
- The final row of the list keyboard is the add button: a single `➕` button.
- Place it after every existing item. Do not put the add button in a separate message, a separate action block, or a separate keyboard below the list.
- If the list is empty, the same message contains just the `➕` button as its list control; do not add an empty-state message or placeholder item unless the product explicitly requires one.
- The meaning of `➕` is determined by the list being displayed. For example, on a task list it starts task creation; on a category list it starts category or object creation as allowed by that category; on a list of projects it starts project creation.
- If the current list context determines exactly one item type, the button can start that item's creation flow directly.
- If more than one item type can be added, keep the single `➕` button at the end of the list. After it is pressed, ask the user to choose the type in the next step. Do not replace the list's add button with several type-specific buttons.
- The add flow may use a temporary prompt or choice screen after the button is pressed. This does not change the rule that the entry point remains the final button in the list message.
- Navigation and contextual actions, such as back, rename, or delete, may remain in a separate actions message when appropriate. The add button is not a contextual action and must stay with the list.

This rule applies to all list screens, including main/root lists, category lists, task lists, and lists of nested entities. Apply it consistently whether the list has many items, one item, or no items.

## Single-message interaction flows

Creation and editing are interaction flows, not ordinary list screens. Keep each such flow in one Telegram message:

- When a user starts creating or editing an item, transform the originating screen message into the first step of the flow instead of sending a second message and leaving the originating screen in place.
- If the originating screen has a separate contextual-actions message, remove that actions message when the flow starts. During the flow, keep only the single message being used for the prompt and its inline keyboard.
- Edit that same message as the user advances through prompts, choices, and input steps. Do not create a new message for each step.
- Keep the flow's prompt and its inline keyboard together in that one message.
- On successful completion, replace the flow message with the originating screen, refreshed to show the saved result. This should be the same screen the user would return to after cancelling the flow.
- Apply this pattern to all creation and editing flows, including multi-step forms and nested entities. Project-specific standards may define the steps and fields, but should not create a separate message for each step.
- If Telegram cannot edit the current message for a particular interaction (for example, because the message type or API constraints prevent it), use the smallest practical fallback and preserve the one-message flow wherever possible.

## Cancellation from creation and editing flows

Every screen in a creation or editing flow must include a persistent `←` button:

- The button is available at every step, including type selection, text input prompts, and confirmation screens.
- Pressing it cancels the entire current creation or editing operation, discards all unsaved changes and temporary flow data, and returns to the originating screen.
- The originating screen is the same screen that is shown after successful completion, refreshed with current saved data. On cancellation, no new item or edit is saved.
- The `←` button in these flows means “cancel this operation and return to its origin”; it does not mean “go back one step” within the form. If step-by-step navigation is needed, it must be represented separately and must not replace the persistent cancellation control.
- Clear the flow state and any temporary data on cancellation so that a later interaction cannot resume or accidentally submit the abandoned operation.
- If the operation has already been committed, the cancellation control must no longer be offered as though the operation were still unsaved.

## Back and ordinary navigation

- Use the icon-only `←` for returning to the previous screen when the destination is clear.
- Do not append “назад”, “вернуться”, “к списку”, or the destination screen name when the action is clear.
- Keep ordinary navigation distinct from cancellation in the callback and state logic, even when both use the same visual arrow.
- Navigation and contextual actions may remain in a separate actions message on list or detail screens. The single-message rule applies to the creation or editing flow itself.

## Contextual action screens

When a list or detail view has a separate message for contextual actions, keep the action message heading simply as `действия`:

- The immediately preceding list or detail screen establishes the context. The action screen operates on that current block or selection.
- Do not repeat the category, list, project, object, or other context in the heading (for example, avoid `действия для ежедневных задач`).
- Put only the available operations in the action keyboard, such as edit, delete, pause, or other actions relevant to the current context.
- Do not add explanatory navigation or action labels that restate the context already visible in the preceding screen.
- Preserve a clear and stable relationship between the context screen and its action screen. The action screen must never be ambiguous about which block it belongs to.

## Edit and rename

- Use `✏️` for editing or renaming.
- Add a short noun when the screen has multiple editable entities or fields: `✏️ категория`, `✏️ объект`, `✏️ название`, `✏️ описание`.
- Avoid phrases such as “переименовать категорию” or “редактировать описание”.
- If the screen has only one obvious editable target, the icon alone may be used.
- Once editing begins, follow the single-message interaction-flow and cancellation rules above.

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

## Consistency across projects

- Apply the list-screen rule above consistently across Telegram bot projects. A project-specific document may define what an item is or which item types are permitted, but should not move the add button away from the end of the list.
- Apply the single-message interaction-flow and persistent cancellation rules consistently across Telegram bot projects. Project-specific documents may define local flow steps and return destinations, but should not weaken the one-message flow or remove the cancellation control from any unsaved step.
- Keep the shared action vocabulary consistent: `➕` adds, `←` navigates back or cancels the current flow, `✏️` edits, and `🗑` deletes.
- Project-specific differences belong in the meaning and subsequent flow of an action, not in the placement of the add button or the basic behavior of creation and editing flows.
