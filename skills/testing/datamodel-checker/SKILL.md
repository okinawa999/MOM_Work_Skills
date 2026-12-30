---
name: datamodel-checker
description: Review data-model documents for structural completeness, naming consistency, types, references, inheritance, relationships, and business-lifecycle coverage. Use when checking a model specification or comparing it with user-supplied authoritative standards.
---

# Data Model Checker

## Establish the rule source

Ask which model document and version should be reviewed and which standards or reference catalogs apply. Do not assume a vendor-specific naming scheme or fixed built-in model set. When dependencies are missing, list them and mark the related checks blocked rather than inventing expected values.

## Review dimensions

1. Document structure, version metadata, change history, and terminology.
2. Consistency of entity, property, table, and column names against the supplied convention.
3. Type and length validity, required fields, constraints, and nullability.
4. References to enumerations, classifications, units, and other models, checked against supplied catalogs when available.
5. Parent/child and interface relationships, duplicate or conflicting inherited properties, and cycles.
6. Cross-section consistency and table/document formatting.
7. Business design: whether the declared use needs resources, definitions, plans, execution, collected facts, tracking, or analysis; identify only relevant missing links.

Standards such as ISA-95 may provide a review lens when the domain and user ask for it. Clearly label standard-derived rules versus project conventions and reviewer suggestions; do not present an internal interpretation as verbatim standard text.

## Findings and boundaries

For each finding give location, rule source, evidence, impact, and a concrete correction or question. Separate errors, warnings, suggestions, and checks blocked by missing references. Avoid modifying the source model unless requested. Do not infer that a relationship is invalid merely because its target is outside the supplied files.
