---
name: playwright-interactive
description: Debug or verify a local web or Electron interface with Playwright, especially when repeated interaction, live DOM inspection, screenshots, browser logs, or visual state comparison are useful. Use an existing persistent browser session when the environment supports one; otherwise use a small standalone Playwright script.
---

# Playwright Interactive Testing

## Preconditions

Confirm the target application, local project directory, runtime, and whether a server is already running. If code is outside the supplied workspace, ask where it is and whether to download its repository. Do not install packages or start a service without checking the project instructions and user intent. Never use credentials or session state from another user or environment.

## Build a focused QA inventory

List the requested behaviors, user-visible controls, state transitions, expected results, and claims to verify. Map every intended final claim to a check. Include at least two relevant boundary or failure-path checks when the task warrants them.

## Session workflow

1. Reuse a live browser or Electron session if available; otherwise launch the correct runtime once and keep its handles for the current task.
2. Inspect the rendered interface before choosing selectors. Prefer accessible roles, labels, and stable application selectors over positional guesses.
3. Exercise normal user actions and observe resulting UI state, network or console errors, and persisted effects where relevant.
4. After renderer-only edits, reload; after startup or main-process edits, relaunch. Recreate contexts when switching between viewport-emulated and native-window checks.
5. Run functional checks separately from visual checks. Check target viewport fit and capture screenshots only when they support a specific claim.
6. Report passed, failed, blocked, and not-run checks separately. Preserve original failures; do not turn a timeout or missing evidence into a pass.

## Boundaries

Use only the environment and accounts authorized for the task. Do not submit forms, delete data, trigger payments, alter production records, or perform other side effects without explicit authorization. Avoid broad setup changes; keep generated scripts, screenshots, and traces in an approved test/output directory and inspect them for sensitive data before sharing.

Clean up the browser session when the task ends, but do not reset a shared persistent session mid-task unless recovering from a confirmed stale state.
