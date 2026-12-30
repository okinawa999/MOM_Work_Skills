---
name: small-tool-development-and-delivery
description: Use this skill when planning or building a focused utility, script, desktop helper, or small internal tool. It turns a concrete user problem into a bounded, testable, documented deliverable, while checking existing code and asking where source lives or whether a repository should be downloaded before modifying an existing project.
---

# Small Tool Development and Delivery

Build the smallest dependable tool that solves a real recurring problem. Do not make every utility follow a heavyweight multi-agent or enterprise architecture process; increase design and verification effort only when data sensitivity, destructive actions, external systems, or operational impact warrant it.

## 1. Anchor the task and existing code

Clarify the user, task, current friction, expected outcome, and how success will be checked. For an existing tool, first inspect the supplied workspace. If source is missing, ask for its location. If it is in a remote repository, ask whether to download or clone it and which branch, tag, or commit to use. Do not silently start from a different codebase.

Confirm the allowed project directory and whether the tool may read or write files, call external services, or access databases. Do not infer permission for destructive or external actions from a request to build the tool.

## 2. Define a small contract

Before implementation, record:

- Inputs, including formats and required fields.
- Outputs, including destination, naming, and success/failure shape.
- Dependencies and supported runtime/platform.
- The permitted read/write boundary.
- Expected behavior for invalid input, missing files, partial failure, timeout, and cancellation.
- One or more acceptance checks a user can verify.

If an important contract is unclear, ask one focused question or produce a reversible proposal before coding.

## 3. Choose the minimum design

Prefer a single clear workflow and a small number of modules. Add a protocol, plugin system, database, background service, or multi-agent plan only when the confirmed requirements need it. Keep domain rules separate from UI or transport where this materially improves testing or future reuse.

For file processing, validate the selected source, restrict writes to the approved output directory, avoid overwriting without confirmation, and use atomic output where practical. For network or API use, define timeout, retry, pagination, rate-limit, and partial-result behavior. For sensitive inputs, use approved secret injection and redact logs.

## 4. Implement and verify

Build in small, reviewable steps. Cover normal use, invalid input, boundary cases, failure handling, and the relevant security or write boundary. Use representative sanitized fixtures; do not include real credentials, customer records, internal endpoints, or production data in tests.

Run the directly relevant checks and report exact results. Separate tested behavior from assumptions and items not verified on the target platform. If a failure is unrelated to the change, identify it rather than hiding it.

## 5. Package for another person

Provide a concise README containing: what problem the tool solves, supported platform/runtime, installation or launch steps, one typical example, expected outputs, limitations, and troubleshooting. Include a sample configuration with placeholders, not secrets. Record version and changes only when the project has a versioning practice.

Before sharing, inspect the complete file list for personal data, internal URLs, tokens, logs, cache files, test outputs, and bundled dependencies with unclear licensing. State whether the tool is a prototype, locally verified, or ready for broader use. Do not claim production readiness without evidence.

## 6. Handoff

Summarize the files changed, verification performed, remaining risks, how to run the checks again, and the next owner/action. Do not commit, push, publish, or replace an established release unless the user requested that action and the changed scope has been inspected.
