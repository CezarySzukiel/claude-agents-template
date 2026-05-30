# Architectural principles

> **TEMPLATE — replace the guidance below with YOUR project's load-bearing invariants.**
> Agents read this file to know the rules they must never break; it is auto-loaded every session. Delete this banner once filled in.

List your non-negotiable rules. For each: state the rule, then *why*. Cover the categories that apply (delete the rest, add your own).

## Boundaries / layering
Document how the major parts are separated and what may depend on what, so agents don't create cross-layer coupling.
> e.g. "The client and the API are separate; they communicate only over the documented contract."

## Layer responsibilities
State what logic belongs in each layer (entry points stay thin; domain logic lives in one place) so rules don't leak into the wrong layer.

## Single source of truth
Note that each domain owns its data and others reference it rather than duplicating, to prevent divergent copies.

## Schema / data changes
Describe how the schema evolves (migration discipline) and any portability target, so changes ship safely.
> e.g. "Every schema change ships as a migration; the schema must run on the dev engine and the prod engine."

## Reference / config data
Clarify what lives in code (stable enums) vs. the data store (dictionaries that change over time), so config goes to the right place.

## Asset / file storage
State where large or binary assets live and what the data store keeps instead (metadata only), to avoid bloating the database.

## Security / privacy
Record the auth model, what must never be logged, and any regulatory constraint, so sensitive data is never mishandled.

## Localization
If the UI is translated, say where strings live and the tone/address rules, so copy stays consistent and out of the code.
