# Testing

> **TEMPLATE — replace the guidance below with YOUR project's test strategy.**
> Agents read this file to know how to verify their changes and what bar a feature must clear before phase exit. Delete this banner once filled in.

State your testing stance in a line or two: when tests are written (with the feature, not after?) and what "done" requires.

## Stack

Document each test layer you run: what kind of test, which runner/tooling, and where the tests live. A small table works well. Note any tooling that is planned but not yet installed.

> e.g. | Layer | Tool | Location | — one row per layer (unit, integration, end-to-end).

## Workflow

List the steps that are non-negotiable: when tests get planned, when they get written, which suites run after a change, and what phase exit demands. Say what to do when a test genuinely cannot be written.

## Conventions

Capture naming, layout, and fixtures so tests stay consistent: file/function naming, how the test tree mirrors the source tree, shared setup, and any isolation rule (e.g. tests must not touch shared/real state).

> e.g. "Integration tests run against a throwaway store per test — never the shared environment."

## Test the seams

Enumerate the boundaries every feature must cover so nothing slips through. List the categories that apply to your system (auth/permissions, input validation, state transitions, critical pipelines, side effects) and what to assert at each.

## Interactive vs. committed checks

If you drive the app live to smoke-verify during development, say how that differs from checked-in regression specs, and which flows are worth a persistent spec. Live verification is not a substitute for a committed test.

## When tests don't belong

Name what you deliberately do not test (third-party/framework internals, generated code) so effort goes where it matters.

## Coverage gate

State your coverage threshold (if any), how it is enforced, and how to read a run when both tests and coverage report at once.
