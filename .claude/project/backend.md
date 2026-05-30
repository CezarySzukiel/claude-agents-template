# Backend instructions

> **TEMPLATE — replace the guidance below with YOUR project's backend conventions.**
> Agents read this file to follow backend stack, layering, and coding rules when working under your server code. Delete this banner once filled in.

Guidance for work under your backend directory. Assume the root project context is already read.

## Environment setup

State how to run anything: the isolated environment (virtualenv / container / lockfile) and the one command to bootstrap it. Note any external system binaries that are not package-manager dependencies.
> e.g. "Always use the project's isolated environment for every command; install deps with the lockfile."

## Stack

List the language + version, the web framework, the data-access layer, and the migration tool. Why: agents must pick the right libraries and not introduce alternatives.

## Layering

Describe how requests flow through the layers (entry/route → domain/service → data/model) and the rule for what may depend on what. Why: keeps business logic out of handlers.
> e.g. "Route handlers stay thin: parse, authorize, delegate, serialize — domain logic lives in the service layer."

## Naming

State the casing conventions for modules, functions, classes, and constants, plus model/table naming rules. Why: consistency across the codebase.

## Auth

Describe the auth model (token type, hashing, where identity is resolved) and how roles/permissions guard routes. Why: every protected route must enforce it the same way.

## Validation

Say where input validation lives, what status/shape a failure returns, and to avoid scattered ad-hoc checks. Why: predictable error contracts for clients.

## Reference data

State what belongs in code (stable enums/config) versus the database/config store (values that change over time), and how seed data is loaded. Why: avoids hardcoding mutable data.

## Files & uploads

Describe how binary/large uploads are handled: validation (type, size), filename safety, where bytes are stored, and what the database keeps instead. Why: security and storage hygiene.

## Logging

State the log format, levels per environment, and what must never be logged (secrets, personal data, raw payloads). Reference any regulatory constraint. Why: privacy and debuggability.

## Tests

State where tests live and how they mirror the source tree, when they are written, the coverage/quality gate, and which lint/type tools run. Why: a feature without a test does not ship.
> e.g. "Test the seams: auth guards, validation shapes, state transitions, and critical pipelines."

## Comments

State the docstring expectation for public APIs and the rule for inline comments (explain WHY, not WHAT). Why: readable code without noise.
