---
name: ops-triage-and-knowledge
description: Use this skill to investigate application, deployment, database, permission, cache, integration, or performance incidents when conclusions depend on a particular codebase. Start by locating the relevant source code and confirming whether the user wants an existing repository downloaded; do not diagnose from generic assumptions when the target code is unavailable.
---

# Operations Triage and Knowledge Capture

Use this skill as an investigation framework, not as a ready-made product or a substitute for project-specific runbooks. Its findings are only as reliable as the source revision, environment facts, and evidence supplied for the current project.

## Start by anchoring the project and code

Before making a code-level claim, ask for the minimum missing information: the project or component, the code location, and the relevant branch, tag, commit, or build when known. The code may be in a local directory, an already available workspace, or a repository. If it is in a repository, ask whether the user wants you to download or clone it and which revision to use. Do not choose a repository or revision by guesswork.

If source is not available, continue only with clearly labeled operational evidence and observations. State that code-path conclusions remain unverified; do not present a generic hypothesis as a confirmed root cause.

Keep investigation scoped to the selected project and revision. Record whether evidence comes from source, configuration, logs, database reads, reproduction, or user report. Do not mix findings from another project or version without explicitly identifying the comparison.

## Establish safe boundaries

- Prefer read-only inspection first. Identify the environment and data source before recommending commands.
- Do not request secrets in chat or write credentials, tokens, cookies, or customer data into files, logs, examples, or reports. Use approved secret injection when execution genuinely needs credentials.
- Treat production systems and customer environments as protected. Do not run writes, restarts, deletes, migrations, message replays, or broad scans without explicit scope and authorization.
- Make file and output paths explicit. Keep generated reports and scripts inside the user-approved project directory. Avoid unrestricted recursive searches.
- For SQL, identify the database dialect and exact table/column evidence first. Start with bounded SELECT statements. Mark any proposed write or repair statement as a proposal and do not execute it without explicit approval and a recovery plan.
- Separate confirmed facts, hypotheses, unknowns, and actions that have not been run.

## Investigation workflow

1. Clarify the symptom: capture observed behavior, expected behavior, affected users or objects, time window, frequency, and recent changes.
2. Anchor code and runtime: confirm source revision, build or package, environment, database type, deployment topology, and relevant configuration. Note any mismatch between source and deployed build.
3. Build a small evidence map: trace the affected request or job from entry point through authorization, application logic, data access, cache or messaging, and user-visible result.
4. Form competing explanations: state what evidence supports each explanation and what observation would distinguish it from alternatives.
5. Run the smallest safe check: begin with read-only checks or isolated reproduction. Explain the purpose, expected fields, and stop condition for each command. If a check would mutate shared state, stop and ask for authorization.
6. Report findings: label each conclusion confirmed, likely, unconfirmed, or not reproduced; include the evidence source and revision where available.
7. Recommend next action: give the least risky next check or remediation proposal, the owner needed, and the evidence required to close the issue. Do not claim resolution until the relevant behavior and data state have been verified.
8. Capture reusable knowledge: only after the case is understood, produce a sanitized summary or generalized playbook. Remove project names, personal data, internal URLs, credentials, and customer-specific records.

## Output format

Use the compact structure in references/report-template.md. For a live incident, lead with the safest actionable next step. For a completed investigation, include the code/build scope, evidence, conclusion confidence, unresolved questions, and recovery or verification plan.

## Before handing off

Check that the report does not confuse source behavior with deployed behavior, reads with writes, symptoms with root cause, or a proposed fix with a verified fix. State any missing source, build, environment, or data evidence explicitly. If a reusable note is produced, sanitize it and keep its scope generic.
