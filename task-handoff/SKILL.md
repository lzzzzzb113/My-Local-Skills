---
name: task-handoff
description: Create a durable handoff for work that will continue in another session, agent, or by a colleague. Use when the user asks to hand off, transfer, summarize for continuation, or prepare a resumable brief; not for a normal recap of completed work.
---

# Task Handoff

Create a brief that lets the next owner continue without relying on chat history. A useful handoff records the verified present state and the work still needed; it is not a chronological transcript or a long summary of everything discussed.

## Build the handoff

1. Identify the recipient, the work that must continue, and any explicit boundary such as files they may change or actions that still need approval. Infer these from the current task when clear.
2. Verify the current state from the relevant files, version-control status, running processes, and existing artifacts. Distinguish what is complete, in progress, blocked, and merely proposed.
3. Use [references/handoff-template.md](references/handoff-template.md) for a substantive task. Omit sections that add no information for a very short handoff.
4. Put the next owner's immediate next action first in `Next action`. Include exact file paths, commands, branch names, artifact links, or issue references when they determine where or how to continue.
5. Record decisions and constraints that would otherwise be rediscovered, including any rejected approach whose reason still affects the work.
6. Report validation truthfully. Say what was run and what it showed; list required checks that have not run.
7. Write the handoff to the location the user requested. If no location was requested, place it beside the project work as `HANDOFF.md` only when a saved artifact clearly helps; otherwise provide the brief in the reply.

## Content rules

- Base claims on current evidence. Recheck state immediately before handing off when files or external systems may have changed.
- Include unfinished work and blockers explicitly. Do not imply that a proposal was implemented, a check passed, or a change was published without evidence.
- Preserve user constraints and approval boundaries. Name any action the next owner must not take without authorization.
- Keep private values, credentials, tokens, and personal data out of the handoff. Give the location or environment variable name instead of the value when access details are necessary.
- Link supporting context in one place rather than copying long logs, diffs, or documents into the brief.
- Write in enough detail to resume from a cold start, but remove conversational history, generic project descriptions, and advice the next owner can derive from the repository.

## Check before returning

- Can the next owner state the objective, current condition, and first action without reading the prior chat?
- Are completed and pending items distinguishable?
- Does every referenced artifact exist and have enough location information to find it?
- Are blockers, verification gaps, approval boundaries, and material risks visible?
- Does the handoff avoid secrets and unnecessary transcript detail?
