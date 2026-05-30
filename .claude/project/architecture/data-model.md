# Data model foundations

> **TEMPLATE — replace the guidance below with YOUR project's data model.**
> Agents read this file to learn the domain entities, their boundaries, and where data and assets live before touching the schema. Delete this banner once filled in.

Point to where the authoritative definitions live (the model/schema source), then capture
the shape and the rules here so agents do not have to reverse-engineer them.

## Domain entities

List the major areas of the domain and the entities each one owns. A small table works
well: area, the entities/models in it, and a one-line note on what each area is for.

> e.g. one row per bounded area — users/auth, the core business objects, the activity or
> audit records — with a note on what each is responsible for.

## Entity boundaries & ownership

State which area owns which data and how areas relate. The rule of thumb: one source of
truth per concept; other areas reference it (by key) instead of duplicating it.

> e.g. "Do not collapse these areas; reference across areas by foreign key, never copy."

## Asset / file storage

Describe where large or binary assets live and what the database stores instead. Note any
derived artifacts, the on-disk/object layout, and whether assets are public or need access
control.

> e.g. "Binary assets live outside the database; the DB holds metadata and a path/key only."

## Auth & identity

Summarize the authentication model and where identity is resolved. Note where role/permission
checks happen and the one place that decodes/validates credentials so it is not duplicated.

## Portability / evolution

State how the schema is created and changed (e.g. migrations) and any constraint it must
satisfy across environments (which engines or platforms it must run on). Cross-link the
principle that enforces it.
