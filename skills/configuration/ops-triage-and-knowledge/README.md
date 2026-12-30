# Ops Triage and Knowledge Capture

A project-agnostic workflow for safe, evidence-based operational troubleshooting. This is a framework, not a collection of ready-to-run commands or a substitute for a project's own runbooks.

## Key behavior

- Anchors source code, build, environment, and database before code-level conclusions.
- Asks where code lives and whether a repository should be downloaded when the source is not already available.
- Separates facts, hypotheses, unverified claims, and actions not yet executed.
- Starts with bounded read-only checks and treats writes or production actions as approval-gated.

## Contents

- SKILL.md: trigger, safety boundaries, investigation flow, and completion checks.
- references/report-template.md: concise investigation report format.

## Limitations

The skill does not include project code, credentials, production runbooks, customer data, internal endpoints, or database scripts. Users must supply or authorize access to the relevant source and evidence. Recommendations must be reviewed against the target project's standards and operational approvals.

No software license is declared by this package.
