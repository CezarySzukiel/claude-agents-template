# Conventions

> **TEMPLATE — replace the guidance below with YOUR project's cross-cutting conventions.**
> Agents read this file to name and shape things the same way every time. Delete this banner once filled in.

Record the shared rules that span layers. For each: state the rule plainly so agents apply it without guessing. Keep the sections that apply (delete the rest, add your own).

## Database / storage naming
State the casing, language, and pluralization for tables/collections and fields, plus how keys and relations are named, so stored names stay uniform.
> e.g. "Identifiers use one consistent case and language; relation fields are named after what they reference."

## Reference / lookup data
Note how lookup entries are named and how each row carries a stable machine code separate from any display label, so logic keys off the code and the UI off the label.

## API / interface style
Define the shape of public endpoints or interface names — casing, resource naming, and any fixed entry points (such as a health check) — so consumers see a predictable surface.
> e.g. "Resources are plural and use one consistent case; one well-known path reports service health."

## Strings / i18n policy
State that user-facing text never lives in code, where translated strings are stored, and how keys vs. values are split, so copy stays out of logic and easy to translate.

## Glossary pointer
Point to the authoritative term list and say which form (machine vs. display) code uses vs. what the UI shows, so vocabulary stays consistent as new terms appear.
> e.g. "Link the canonical glossary here and extend it whenever a new business term enters the code."
