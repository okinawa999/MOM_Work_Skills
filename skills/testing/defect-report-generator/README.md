# Defect Report Generator

Converts rough test observations into neutral, reproducible defect records. It splits independent problems, preserves evidence boundaries, and uses CSV only when the user supplies or requests a target import template.

The skill does not assume a tracker, severity scale, project key, owner, due date, or status. Check screenshots, logs, and examples for credentials, personal information, and customer data before sharing.

Invoke the [Skill](SKILL.md) with the observed behavior, steps, expected result, and available evidence. It returns Markdown by default; tracker-specific exports require a supplied template. No tracker integration or import validation is bundled.
