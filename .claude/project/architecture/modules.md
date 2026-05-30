# Functional areas

> **TEMPLATE — replace the guidance below with YOUR project's functional areas and ownership.**
> Agents read this file to know which part owns what so they touch the right place. Delete this banner once filled in.

## How areas map to code

Describe the structural pattern: is the codebase split module-per-folder, or layered by
responsibility? State where each layer of an area lives (entry point, logic, data,
client) so an agent can find or place code consistently.

> e.g. "Each area is an entry point in `<routes-dir>` backed by logic in `<logic-dir>`, with data definitions in `<data-dir>`; the client mirrors areas in `<client-dir>`."

## Area inventory

List each functional area and what it owns. Keep one row per area; the Scope column is
the source of truth for ownership boundaries (who owns what data/behavior).

| Area | Entry point | Scope |
|---|---|---|
| `<area>` | `<file/route>` | What this area is responsible for. |
| `<area>` | `<file/route>` | What this area is responsible for. |

## Adding a new area

Spell out the checklist for introducing an area: where to add each layer, where to
register it, and any cross-references to follow. This keeps new areas consistent and
keeps ownership from blurring.

> e.g. "Add the entry point, register it in the app root, put logic in its own module, define data/contract types, add a matching client, and keep handlers thin — see [principles.md](principles.md)."
