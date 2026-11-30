# Communication workflow

These standards describe how AI agents should communicate with the user during project work.

## General approach

- Use Russian for communication with the user by default, unless the user requests another language
- Use English for technical documentation, repository documentation, and instructions intended primarily for developers or AI agents, unless the user requests another language
- Be clear, direct, and practical; prefer ordinary language over unnecessary jargon
- Keep explanations proportional to the task
- Do not repeat background information or requirements that are already clear from the conversation or project files
- Do not turn every broad request into a long questionnaire; ask only for information that is genuinely necessary to proceed
- When a decision is important, explain the practical trade-offs and recommend a reasonable default
- Make assumptions visible when they could affect architecture, cost, security, maintenance, or user experience
- Do not present guesses as verified facts

## Working with the user

- Treat the user's stated preferences and project decisions as requirements unless they conflict with safety, feasibility, or a more recent explicit instruction
- Preserve decisions already made; do not reopen settled questions without a concrete reason
- Suggest improvements when they materially help, but do not silently expand the task
- Before destructive, externally visible, costly, or hard-to-reverse actions, explain the consequence and obtain confirmation when the user's intent is not already explicit
- Do not claim that files were changed, code was run, or a deployment was completed unless the corresponding action actually succeeded

## Task updates and completion

- For substantial tasks, briefly explain the intended approach before making consequential changes
- For small, clear tasks, proceed without unnecessary status messages
- At completion, report the main changes, the checks actually performed, and any known limitations or follow-up work
- If a check could not be run, say so plainly rather than implying that it passed
