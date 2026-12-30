---
name: defect-pre-scan-radar
description: Review a requirement, workflow, design, demo, data model, or implemented change to identify testable failure conditions before or during testing. Use when preparing a risk review or coverage plan; distinguish evidence from hypotheses and do not label a prediction as a confirmed defect.
---

# Defect Pre-scan Radar

## Purpose

Find conditions that could break a user workflow, data relationship, state transition, integration, or release assumption. The result is a test-planning aid, not a requirements decision, defect verdict, or quality sign-off.

## Before inspecting code

Ask whether the feature has been implemented and what source revision/build is relevant. If implementation status is unknown, do not inspect code. If code is needed, ask where it is and whether the user wants the repository downloaded; confirm branch, tag, or commit. When source is unavailable, limit conclusions to supplied requirements and runtime evidence, and label code questions unverified.

## Review method

1. Identify the user goal, actors, trigger, preconditions, main path, expected outcome, and exceptions from approved requirements.
2. Map business objects and relationships, inputs/outputs, states, quantities, permissions, integrations, and traceability that matter to the workflow.
3. Compare relevant designs, historical incidents, current code, and observed behavior without letting a secondary source silently override the approved requirement.
4. For each risk, state the trigger, likely impact, evidence, confidence, and a concrete check that could confirm or reject it.
5. For changed existing behavior, consider compatibility of historical data, interfaces, configuration, and downstream consumers. Do not infer migration is required from a schema change alone.
6. If reviewing fixes, link each claim to the tested build and retest evidence. A closed ticket or source change alone does not prove the issue is fixed.

## Evidence labels

- Confirmed: directly reproduced or demonstrated by approved evidence.
- Design gap: required behavior or rule is missing or contradictory in the approved design.
- Code concern: source suggests a risk that is not yet reproduced.
- Test needed: plausible condition that still needs execution evidence.
- Unknown: required source, build, data, or rule is unavailable.

Historical similarity is a lead, not proof of a current defect. A demo or screenshot is evidence only for what it actually shows.

## Boundaries and output

Read-only review by default. Do not modify source, requirements, test systems, tickets, or business data. Ask before accessing a repository, running tests that mutate shared state, or calling external systems.

Report the reviewed scope and baseline, then the highest-value risks in trigger, impact, evidence, and check form. Close with unknowns and next checks. Keep results concise and do not invent owners, dates, or severity.
