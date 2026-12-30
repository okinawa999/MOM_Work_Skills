# Baseline and Design Review

Compare a versioned data model design with a supplied read-only database metadata snapshot. The skill preserves unmatched fields, labels machine differences as review candidates, and supports a full recheck after a repair.

## Inputs and outputs

- **Inputs:** design files and version, complete metadata snapshot and capture details, database dialect, and output location.
- **Outputs:** input manifest, alignment evidence, difference candidates, blockers, and a human review queue.

## Use

Provide the design revision and metadata snapshot, then ask for a comparison or repair recheck. The skill works from the supplied evidence; it does not provide a database connector.

## Dependencies and validation

- Requires the model or agent to read the supplied design and metadata formats.
- No executable scripts are included in this public version.
- Method-level structure validation is pending; no external database run is claimed.

## Limits

The review is read-only. A detected mismatch is a candidate until a human confirms its meaning. Snapshot completeness, freshness, and scope determine the strength of the result.

[Skill instructions](SKILL.md)
