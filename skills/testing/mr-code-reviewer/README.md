# Merge Request Code Reviewer

A code-review workflow for confirmed repository diffs. It prioritizes correctness, security, compatibility, reliability, and maintainability, with actionable findings tied to a specific revision and location.

The skill does not assume a Git provider or fetch source without authorization. It does not modify branches or post review comments. Tests are reported as run, not inferred from the presence of test files.

Invoke the [Skill](SKILL.md) with an authorized checkout and exact commits, or supply a diff directly. The output is a prioritized finding list with evidence and verification gaps. No bundled scripts or provider integration are required; this edition contains no external-repository review results.
