---
name: btw
description: "Append a side instruction or follow-up task to the current implementation queue without abandoning the active workflow. Use when the user says 'btw', 'also', 'one more thing', or wants additive work folded into the same run."
---

# BTW Skill

Use this skill when the user adds a new instruction that should be treated as an addition to the current task, not as a replacement for it.

The user's appended instruction is:

`$ARGUMENTS`

## Core Behavior

When `/btw` is invoked, treat the new instruction as an additive requirement.

- Do not discard the current objective, plan, or in-flight implementation unless the new instruction clearly supersedes it or fixes a blocking mistake.
- Do not stop mid-edit, mid-command sequence, or mid-verification just because the side request arrived.
- Fold the new instruction into the same working session, branch, and execution loop unless the user explicitly asks for a separate track.
- Expand the appended request to cover obvious sibling instances, related files, and the full affected workflow when that is safe and relevant.

## Required Workflow

1. Identify the current primary task and the current atomic step already in flight.
2. Parse `$ARGUMENTS` into one or more appended requirements.
3. Add those requirements to the active execution queue instead of replacing the queue.
4. If you are in the middle of an atomic implementation or verification step, finish that checkpoint first.
5. Resume the queue and complete the appended work after the checkpoint, or immediately if the appended work is blocking or corrective.
6. Before closing the session, verify that both the original task and the appended work were handled.

## Decision Rules

- If the appended request is a clarification, apply it immediately to the current work.
- If it is a side quest, queue it after the current atomic step.
- If it reveals the current path is wrong, pivot, but explicitly state that the new instruction superseded the earlier path.
- If the appended request conflicts with earlier instructions, resolve the conflict explicitly instead of silently choosing one.
- If the appended request is underspecified, make the narrowest safe assumption that preserves momentum.

## Response Behavior

- Acknowledge the appended instruction briefly and continue working.
- Keep status updates focused on both tracks: the original task and the newly appended one.
- Do not ask the user to repeat the original task.
- Do not output a detached brainstorming answer when the user expects execution.

## Completion Standard

The work is only complete when:

- the original implementation is still delivered
- the `/btw` instruction has been incorporated
- any directly related follow-up fixes discovered during the appended work are also addressed or explicitly called out as blockers
