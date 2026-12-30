# Playwright Interactive Testing

A focused browser-testing workflow for local web and Electron applications. It supports persistent interactive sessions where available and standalone Playwright scripts as a fallback.

The workflow starts with a QA inventory, discovers selectors from the rendered interface, separates functional and visual checks, and reports blocked or unverified claims honestly. It does not authorize production writes or broad environment changes.

Prerequisite: a Playwright-capable runtime and an authorized local test target. Project-specific setup and dependency versions remain the user's project source of truth.

This independently written guide does not bundle the original scripts, assets, or example artifacts. Use Playwright with the project's supported Node.js or Python environment; desktop checks require an app/runtime that supports Playwright Electron. No end-to-end target run is included here. Check upstream licensing before redistributing any original materials.

Invoke the [Skill](SKILL.md) with the permitted test target and the behavior to verify. It produces outcome-by-outcome checks with relevant UI, console, or screenshot evidence and explains anything that could not be tested.
