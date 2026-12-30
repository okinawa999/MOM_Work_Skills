# Data Model Checker

Reviews a supplied data-model specification against the user's chosen conventions and reference catalogs. It checks structure, naming, types, references, inheritance, and business relationships, while distinguishing confirmed rule violations from suggestions.

No vendor naming scheme or built-in entity catalog is assumed. Provide the applicable standards and reference files; missing dependencies are reported as blocked checks. Domain standards are treated as review lenses, not replaced by project-specific rules.

- Input: model document and revision, applicable standards, and any reference catalogs.
- Output: findings with location, rule, evidence, impact, and a correction or question.
- Use: provide those inputs when invoking the [Skill](SKILL.md). No bundled scripts or external services are required. This public edition was reviewed as a workflow; no external project validation is included.
