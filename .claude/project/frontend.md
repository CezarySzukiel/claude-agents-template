# Frontend instructions

> **TEMPLATE — replace the guidance below with YOUR project's frontend stack and conventions.**
> Agents read this file to build UI that matches your stack, naming, and copy rules. Delete this banner once filled in.

## Stack

State the UI framework/language, build tool, styling approach, and the libraries for routing, server state, client state, forms, and HTTP. Name versions where they matter — so agents pick the right APIs and do not introduce a competing library.

> e.g. "Function components only; one HTTP client module per backend area."

## Naming

Document the casing rules for variables, functions, components, and types, plus the filename convention and how it maps to the exported symbol. Why: keeps the codebase greppable and consistent.

## UI building blocks

Say where reusable primitives live and how feature components are organized. Direct agents to reuse the kit rather than re-rolling buttons/inputs — and name the source of truth for design tokens.

## i18n / localization

If the UI is translated: state that no user-facing literals belong in code, where strings live (a typed key → value store), how they are accessed, and the tone/address rules. Why: enforces a single, reviewable copy surface.

> e.g. "Keys are semantic; values are the translated string, accessed through a helper."

## Copy & format conventions

Document casing for body copy vs. labels, and the locale rules for dates and numbers (canonical form in payloads vs. display form in the UI). Why: keeps formatting uniform and locale-correct.

## Page / area layout

Note where route pages live, how each backend area maps to a client module, and where data-fetching belongs vs. presentational components. Why: keeps responsibilities separated.

## Tests

State the unit/component test runner and the E2E tool (or what to adopt when the first test is needed), and where tests live relative to source. Define the minimum bar today: clean build, clean lint, no console errors on changed pages.

## Comments

State the doc-comment rule for exported symbols and the policy on inline comments (explain non-obvious WHY, never WHAT). Why: types and markup already document the WHAT.
