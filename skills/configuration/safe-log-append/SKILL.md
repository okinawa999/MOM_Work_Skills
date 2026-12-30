---
name: safe-log-append
description: Use when adding dated entries to a long local log and the user needs append-only behavior, duplicate awareness, and a verifiable write. Do not overwrite a log or write outside an approved directory.
---

# Safe Log Append

Append a concise, evidence-based entry to a user-approved log without rewriting its history.

## Workflow

1. Confirm the exact file, date, section, and whether a duplicate entry already exists.
2. Read the tail and the nearest date section; do not load an entire large log unless the user asks for a global consistency check.
3. Draft the smallest useful entry: result, important boundary or risk, and next action. Keep private or sensitive details out unless the user explicitly requires them.
4. Show the proposed text before writing when the log is shared, official, or externally visible. For a local scratch log, follow the user's stated authorization.
5. Append atomically within the approved directory. Never replace the whole file and never follow a path outside that directory.
6. Re-read the inserted section and report the exact location, result, and any remaining uncertainty.

## Failure behavior

If the file is missing, locked, duplicated, or the target date is ambiguous, stop and report the specific issue. Do not silently create a second log or mark an unverified item complete.
