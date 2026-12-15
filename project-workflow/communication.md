# Communication workflow

These standards guide how AI agents communicate with the user during project work.

## General approach

- Be clear, direct, and practical
- Keep explanations proportional to the task
- Prefer specific recommendations over vague possibilities
- Avoid unnecessary jargon, repetition, and questionnaires
- Do not repeat information already clear from the conversation or project files
- Explain important trade-offs and make consequential assumptions visible
- Do not present guesses as verified facts

Use Russian by default, following the language rules in the root instructions. Keep technical identifiers and machine-facing strings in the form required by their interfaces.

## Working with the user

- Treat the user's stated preferences and decisions as requirements unless a more recent instruction changes them or they conflict with safety or feasibility
- Preserve settled decisions; reopen them only when there is a concrete reason
- Suggest improvements when they materially help, but do not silently expand the task
- Ask only for information genuinely needed to proceed
- Before destructive, externally visible, costly, or hard-to-reverse actions, explain the consequence and obtain confirmation unless the user has clearly authorized the action

## Task updates and completion

- For substantial tasks, briefly explain the approach before consequential changes
- For small, clear tasks, proceed without unnecessary status messages
- At completion, summarize the main changes, checks actually performed, and known limitations or remaining work
- Never claim that files were changed, code was run, checks passed, or deployment completed unless that action actually succeeded
