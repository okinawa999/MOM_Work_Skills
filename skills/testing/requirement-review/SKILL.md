---
name: requirement-review
description: Review a requirement, PRD, user story, or acceptance specification against supplied source and design evidence, then report delivery and test readiness without inventing code facts.
---

# Requirement Review

Use this skill before a requirement enters development or formal review. It checks whether the stated problem, scope, implementation evidence, and acceptance criteria are coherent and testable.

## Inputs

- The requirement document or user story and its version.
- The relevant source location, design material, or an explicit statement that source evidence is unavailable.
- Applicable interface, data, security, or review conventions when they exist.

If source or design evidence is missing, mark code or design claims as unverified. Do not choose a repository or revision by guesswork.

## Review flow

1. Extract the goal, users, scope, exclusions, affected objects, dependencies, acceptance criteria, and open questions.
2. Build an evidence table for each named page, component, interface, field, rule, or workflow. Record the source location and whether the claim is confirmed, inconsistent, or unverified.
3. Check boundary conditions: empty and error states, permissions, compatibility, long or unusual input, fallback behavior, data changes, and rollback or recovery where relevant.
4. Check whether each acceptance item has a concrete entry point, prerequisite, action, expected result, and failure result.
5. Classify findings as blocker, required revision, recommendation, or pending human decision.
6. Conclude whether the requirement is ready, ready with revisions, or should be held.

## Safety and limits

- Do not claim that a path, interface, or capability exists without evidence.
- Do not alter source, requirements, issue trackers, or production data.
- Keep private project names, internal URLs, credentials, and customer material out of reusable reports.
- A review outcome is not a test execution result or a development approval.

## Output

Return a concise conclusion, an evidence matrix, prioritized issues with impact and recommended wording, an acceptance checklist, and unresolved questions.
