---
name: defect-report-generator
description: Turn rough issue notes, screenshots descriptions, logs, or test observations into one or more neutral, structured defect reports. Use when the user wants reproducible problem statements or an import-ready CSV; use only a supplied project template and field rules for system-specific exports.
---

# Defect Report Generator

## Clarify and split

Determine whether the material describes one problem or several independent problems. Keep separate issues in separate records. Preserve explicit user-provided facts and distinguish them from inferred details.

## Structure each defect

Capture the applicable fields: title, environment/build, preconditions, reproducible steps, actual result, expected result, impact, evidence, and severity/priority when the user supplies a scale. Write neutrally and specifically. Do not assign a root cause, owner, severity, version, deadline, or status without evidence or an approved rule.

If required fields depend on a tracker, first ask for its template or field rules. Never assume a company's project key, enum list, account naming convention, sprint, or due-date policy. Do not query or create tickets unless the user explicitly requests the action and authorized access is available.

## Output and quality check

Return Markdown by default. Produce CSV only when requested or when a supplied import template defines the output. Validate column order, quoting, line breaks, encoding, and allowed values against that template. Keep unresolved questions outside the defect description and label them for confirmation.

Before delivery, check that each record can be reproduced from its steps, actual and expected outcomes are distinct, evidence is referenced but not fabricated, and sensitive data is removed or masked.
