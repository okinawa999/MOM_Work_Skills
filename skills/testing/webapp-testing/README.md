# Web Application Testing

Playwright-based testing guidance for local or explicitly authorized web applications. It covers static and dynamic targets, rendered-DOM selector discovery, user workflows, boundary cases, console/network signals, and targeted screenshots.

The skill does not prescribe a particular framework or install packages by default. Use the target project's existing run scripts and dependencies; distinguish product failures from unavailable environment or incomplete test evidence.

Requires an authorized test target and a project-supported Playwright runtime and browser. This independently written guide does not distribute upstream helper scripts or assets; check their licenses before redistributing any original materials. No application execution is claimed by this guide.

Invoke the [Skill](SKILL.md) with the page or app location, expected workflows, and relevant viewports. The output is a verification report with passed, failed, blocked, and not-run checks plus sanitized evidence where useful.
