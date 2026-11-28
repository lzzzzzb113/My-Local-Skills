---
name: session-recap
description: Summarize completed or ongoing work into a concise, evidence-based session recap covering outcomes, changes, decisions, verification, and unresolved items. Use when the user asks what happened in a session, what changed, or for a recap or retrospective; not for context compaction or a forward-looking task handoff.
---

# Session Recap

Write a recap that helps someone understand the session's result without rereading its transcript. Focus on the outcome and material evidence, not the order in which the work was performed.

## Build the recap

1. Establish the scope from the request: the current conversation, a named task or thread, or a stated time range. Default to the current conversation.
2. Identify the intended audience and depth when clear. Make a general recap concise; expand technical detail when the user asks for a detailed or audit-oriented record.
3. Verify current facts that may have changed since the work: file existence, version-control status, test results, artifact locations, and external state when relevant.
4. Summarize the outcome first. Then report material changes, decisions and reasons, verification evidence, unresolved items, and useful next steps.
5. Distinguish work that was completed, reviewed but left unchanged, proposed, blocked, or reverted. Do not imply that discussion became implementation.
6. Use [references/session-recap-template.md](references/session-recap-template.md) for a substantial recap or saved artifact. For a short reply, keep only the sections that answer the request.
7. Write to the path the user requested. If no path was requested, give the recap in the reply unless a saved record clearly adds value; then use a descriptive filename such as `SESSION_RECAP.md` and say where it was saved.

## Content rules

- Prefer concrete outcomes and exact identifiers over chronological play-by-play. Include paths, commands, issue numbers, or links when they are needed to substantiate the recap.
- State test and validation results accurately, including checks that did not run and why. A command appearing in the transcript is not evidence that it succeeded.
- Preserve important user constraints, decisions, and rejected options whose rationale affects the result.
- Include unresolved work when it is part of the session's outcome, but leave detailed continuation planning to a task handoff when the user asks for one.
- Keep secrets, credentials, tokens, and unnecessary personal data out of the recap.
- Avoid inventing timestamps, ownership, completion status, or system effects that were not observed.

## Check before returning

- Does the first paragraph communicate the result or current condition?
- Are changed, reviewed, proposed, and blocked work clearly separated?
- Can every material claim be traced to the conversation, a current file, or observed command output?
- Are verification gaps and unresolved items visible?
- Is the recap meaningfully shorter than the transcript while still useful to its intended reader?
