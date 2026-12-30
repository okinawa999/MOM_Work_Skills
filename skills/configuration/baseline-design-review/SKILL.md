---
name: baseline-design-review
description: Compare a supplied data model design with a read-only database metadata snapshot, produce traceable difference candidates, and recheck changes without modifying the database.
---

# Baseline and Design Review

Use this skill when a team needs to compare a versioned data model design with a database metadata snapshot and prepare evidence for human review. It is a review method; it is not a database connection tool or an authorization to query or change a live system.

## Inputs

- The design files and their version or commit.
- A complete database metadata snapshot, its source, capture time, and scope. Prefer a snapshot supplied by an approved read-only tool.
- The target database dialect and an agreed output location.

If the design, snapshot, version, or scope is missing, report the blocker. Do not infer missing schema facts.

## Review method

1. Validate that the design and metadata inputs are readable and cover the same intended scope. Record input versions and snapshot time.
2. Run deterministic checks on table and column names, types, lengths, nullability, defaults, enumerations, and references where those properties exist in both inputs.
3. Build an alignment that retains every design field and every database field. Pair only exact physical names; do not infer renames or semantic equivalence.
4. Emit one evidence row per difference type, with the design location and database metadata evidence. Label results as candidates, blockers, human-confirmed findings, or excluded items.
5. Route semantic questions, inherited fields, public fields, and suspected renames to human review. A machine difference is not automatically a defect.
6. After a repair, take a fresh snapshot and rerun the full comparison. Report resolved and newly introduced differences separately.

## Safety and limits

- Never run DDL or DML. This skill only reviews supplied files and read-only metadata.
- A failed, incomplete, stale, or out-of-scope snapshot blocks a final comparison conclusion.
- Do not claim that differently named fields are equivalent without an explicit design decision.
- Do not call the result a defect until a responsible reviewer confirms it against the applicable design and business rules.
- Keep credentials, production records, internal paths, and customer data out of examples and reports unless an approved workflow explicitly requires them.

## Output

Provide an input manifest, alignment evidence, a concise list of differences and blockers, read-only query suggestions where useful, and a human review queue. State which sources and versions were examined and what remains unverified.
