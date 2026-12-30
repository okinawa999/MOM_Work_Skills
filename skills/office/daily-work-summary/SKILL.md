---
name: daily-work-summary
description: Turn a day's task notes and evidence into a concise engineering-style work summary while preserving completion status, value, blockers, and next actions.
---

# Daily Work Summary

Use this skill when task notes are scattered across checklists, short messages, or activity records and the user needs a brief daily summary. Group related actions into a few meaningful work lines instead of copying every small operation.

## Workflow

1. Confirm the date and the supplied source notes. Separate facts recorded as done, in progress, blocked, not started, and planned.
2. Cluster related notes by outcome or workstream. Keep the main deliverable, the evidence or value, and the remaining boundary.
3. Write each work line with an action, object, result or current state, and material next step when one exists.
4. Preserve important names of artifacts only when they are necessary to find or verify the work. Replace private paths, personal data, credentials, and internal links with neutral descriptions in reusable output.
5. Check that no planned item is presented as completed and no missing evidence is silently filled.

## Output

Return a short summary, usually two to five grouped items, followed by blockers or next actions only when they affect the work. Include evidence links or file references supplied by the user when the output is for internal use.

## Limits

This skill organizes supplied records; it does not infer work from silence, invent results, update an external tracker, or replace an official time record.
