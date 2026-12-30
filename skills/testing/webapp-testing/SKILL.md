---
name: webapp-testing
description: Test or debug a local web application with Playwright using rendered-page evidence. Use for user workflows, DOM inspection, screenshots, console errors, viewport checks, and regression verification. Select setup based on the existing project rather than assuming a framework.
---

# Web Application Testing

## Choose the smallest appropriate setup

Identify whether the target is static HTML or a running/dynamic application. For static pages, inspect the supplied file and use a local file URL or the project's normal preview method. For dynamic pages, confirm whether the project server is running. If it is not, inspect project scripts and instructions before starting one. Do not initialize a package or install dependencies into an existing project without the user's approval.

## Test workflow

1. Convert the request into a short inventory of user behaviors, expected outcomes, relevant viewports, and final claims.
2. Open the target locally and wait for the relevant UI to settle; do not rely on a fixed sleep when a meaningful load or state condition is available.
3. Inspect the rendered DOM and accessible names, then select stable locators. Do not act on a selector inferred from stale markup.
4. Exercise normal user input and at least one meaningful off-happy-path case, such as invalid input, empty results, permissions, or a failed request when applicable.
5. Check visible results and any relevant console/network evidence. Use screenshots for a specific visual question, not as a substitute for behavior checks.
6. Test only requested viewports and states. Record the browser, viewport, and application version when those details affect the conclusion.
7. Summarize checks as passed, failed, blocked, or not run; attach only sanitized evidence.

## Safety

Keep testing local or within the explicitly authorized environment. Avoid real accounts, production data, and destructive actions. Store artifacts in a scoped output directory, and inspect screenshots, traces, and logs for secrets or personal data before sharing.
