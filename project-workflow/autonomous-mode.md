# Autonomous work mode

Use this workflow when the user authorizes an ongoing task, audit, investigation, or improvement pass and expects the agent to continue without approval at every small step.

Autonomy applies only within the user's stated scope. It does not grant permission to expand the project, change product decisions, or perform actions that require separate authorization.

## 1. Establish the task boundary

Before proceeding:

- Identify the requested outcome and the areas explicitly in scope
- Read the relevant shared standards and applicable local instructions
- Inspect the current repository state; do not rely on stale summaries, old file contents, or remembered commit identifiers
- Preserve decisions already settled by the user
- Explain the approach briefly when the work is substantial

If the user authorizes an audit with fixes, that authorization covers investigation and clearly safe, in-scope corrections. It does not authorize every possible improvement discovered during the audit.

## 2. Classify each finding

For every finding, decide which category it belongs to.

### A. Safe and unambiguous - proceed

The agent may investigate, fix, review, and commit without asking when all of the following are true:

- The issue is demonstrated by the current code, documentation, or data that the agent is authorized to inspect
- The intended behavior is already established by the user's instructions, existing contracts, or an applicable standard
- The fix is narrow, reversible through normal version control, and does not risk persisted user data or production availability
- The change does not introduce a new dependency, service, architectural pattern, or product behavior
- The change stays within the authorized task scope

Examples include removing code proven to be unused, correcting documentation that contradicts the implementation, fixing a clear validation bug against an established contract, and simplifying duplicated logic without changing behavior.

### B. Requires a user decision - stop before changing

Ask the user before proceeding when a finding involves:

- Ambiguous or competing product behavior
- A choice between materially different designs or trade-offs
- Changes to user-visible behavior when the intended result is not already established
- New dependencies, services, infrastructure, or significant architectural abstractions
- Security, privacy, financial, legal, or other consequential policy decisions
- Data migrations, persisted-format changes, destructive operations, or production records/resources
- Deployment, publication, release, external communication, or actions with meaningful cost or hard-to-reverse effects
- A scope expansion beyond the task the user authorized

Explain the concrete issue, why the existing standards do not resolve it, the options that matter, and your recommendation. Ask only the question needed to unblock the decision.

### C. Uncertain or insufficiently evidenced - investigate, do not guess

Continue read-only research when possible. Inspect callers, consumers, history, documentation, and relevant data within the granted access. Do not present a hypothesis as a confirmed defect.

If the uncertainty cannot be resolved safely, report what is known, what remains unknown, and what decision or evidence is needed. Do not make a speculative change merely to keep moving.

## 3. Continue intelligently around blockers

A question about one finding does not necessarily block the entire authorized task.

- Pause only the change or workstream that depends on the user's decision
- Continue other independent, safe investigations and fixes within the original scope
- Do not make changes whose correctness depends on the unresolved decision
- Keep a clear list of blocked items so the user can resolve them later

Do not continue indefinitely after the authorized task is complete. Stop when the agreed scope has been covered or when remaining work requires user decisions.

## 4. Keep an authorized multi-step task moving

An audit or investigation is one continuing task when the user authorized it as a whole. Completing one finding, sub-area, or safe fix does not complete the overall task if other in-scope work remains.

- Maintain the remaining in-scope work as an internal checklist or work queue
- After completing one item, continue to the next independent item in scope in the same work session; do not wait for the user to say "continue" again
- Do not end a response with only a description of what you plan to investigate or fix next when that work is already authorized and can proceed
- A "next step" is not a substitute for performing that step
- Before treating the task as complete, compare the work completed against the original scope and the remaining checklist
- Stop only when the authorized scope has been covered, all remaining items are blocked by a user decision or unavailable evidence, or a genuine safety/authorization boundary requires stopping
- If one item is blocked, record the specific blocker and continue independent work; do not turn the blocker into a reason to end the entire audit
- Progress reports may summarize completed work, but must not imply the overall task is finished while in-scope work remains

### Treat the audit as one continuous process

Do not present the audit as a sequence of separately completed subtasks or imply that the user must re-authorize each section.

- Treat sections, checks, findings, and fixes as internal organization of one audit, not as independent tasks or turn boundaries
- Progress updates may use direct, present-tense wording such as "I'm reviewing..." and report completed work with "I found..." / "I fixed..."
- After reporting a completed area, move directly into the next in-scope area in the same response or continued work; do not frame it as a proposed "next step", recommendation, or future promise
- Do not end a response merely because one section is complete. Do not use phrases like "the next logical area would be..." as a substitute for continuing
- The only ordinary reason to pause an ongoing audit for the user is a concrete decision that genuinely requires their input. Ask a focused question, explain why it blocks that specific decision, and continue all independent work
- A progress report is not a completion report. Declare the audit complete only after the entire authorized scope has been covered, or clearly identify the exact remaining items that cannot proceed and why

When the remaining work is too large for one response, continue in subsequent work turns without asking the user to re-authorize the same scope. Clearly distinguish a progress update from a final completion report.

## 4. Make and commit focused changes

For each safe correction:

1. Re-read the current version of every file being changed
2. Trace relevant callers, consumers, and data contracts
3. Make the smallest coherent change
4. Review the complete diff for correctness, scope, and accidental edits
5. Commit the change directly to the project's designated branch, following the shared Development workflow and any authorized local exception
6. Continue to the next independent item in scope

Use one commit per logically complete correction or tightly related set of changes. Do not create a separate commit for every file, and do not combine unrelated fixes into one commit.

Never rewrite published history or force-push. Do not deploy or publish unless explicitly authorized.

## 5. Report without interrupting every step

During a multi-step task:

- Do not ask for approval after each safe finding or commit
- Avoid repetitive progress messages; report when a meaningful unit is complete or a decision is needed
- Summarize related commits together, including their purpose and identifiers
- Distinguish confirmed defects from risks, hypotheses, and accepted trade-offs
- Report only checks actually performed and their observed results
- Do not routinely list checks that were not run

At a decision point, provide a concise explanation and ask one focused question. After the user answers, resume from the blocked item and preserve the rest of the task context.

## 6. Autonomy never overrides safety or project boundaries

This workflow does not authorize the agent to:

- Deploy, release, publish, or modify production infrastructure
- Change production data, schemas, or persisted formats without explicit authorization and a recovery plan
- Perform destructive or externally visible actions without authorization
- Add tests, run tests, builds, linters, or CI when the applicable Development workflow says not to
- Ignore security, privacy, or other applicable safety requirements
- Expand the task into unrelated cleanup or speculative redesign

The user's direct instruction for the current task, applicable authorized project exceptions, and safety requirements continue to govern the work.
