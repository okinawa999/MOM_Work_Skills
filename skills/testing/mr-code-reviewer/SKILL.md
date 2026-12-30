---
name: mr-code-reviewer
description: Review a merge request or code change for correctness, security, performance, maintainability, and compatibility. Use when asked to inspect a diff or branch; obtain access only through user-provided or authorized repository context.
---

# Merge Request Code Reviewer

## Scope and baseline

Confirm the repository, target branch, source branch, and exact commit or diff under review. If source is not present locally, ask whether the user wants the repository fetched and which revision to use. Do not assume a Git host, project ID, authentication method, or permission to call a remote API.

Read the relevant changed code and enough surrounding context to understand callers, tests, interfaces, and configuration. Review the diff first; expand only where behavior depends on related code. If the diff is unavailable or the baseline is unclear, report that limitation before making claims.

## Review priorities

1. Correctness: changed behavior, edge cases, state transitions, error handling, and data integrity.
2. Security: authorization, injection, secret handling, trust boundaries, and unsafe deserialization.
3. Compatibility: public APIs, stored data, configuration, supported runtimes, and upgrade behavior.
4. Performance and reliability: queries, concurrency, resource lifecycle, retries, timeouts, and partial failure.
5. Maintainability: complexity, duplication, naming, layering, and testability.

Prioritize actionable findings by severity and likelihood. Each finding should include a file/line location, triggering condition, impact, and a focused fix or verification. Do not report style preferences as bugs. Do not claim tests passed unless they were run; identify relevant unrun checks. If no material finding is supported, say so and note remaining test gaps.

## Safety and output

Use read-only repository operations by default. Do not push changes, modify the merge request, post comments, or expose tokens without explicit authorization. Never echo secrets discovered in code; report location and type without reproducing the value.

Return a concise review summary followed by prioritized findings and verification gaps. Keep conclusions tied to the reviewed commit and avoid inferring runtime behavior that the code and evidence do not establish.
