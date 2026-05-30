# Data migrations

> **TEMPLATE — replace the guidance below with YOUR project's data migrations.**
> Agents read this file to learn how one-time data moves are planned, run, and rolled back before they touch live data. Delete this banner once filled in.

Document each one-time or cross-engine data migration here (moving data into a new store,
switching engines, a one-shot cutover). This is not for routine schema changes — capture
those wherever your schema evolves. One entry per migration; keep finished ones for history.

## Scope & source -> target

State what data moves and from where to where: the source store, the target store, and the
boundary (which entities, which rows). Note whether it is a one-shot cutover or a repeatable
sync, and which side becomes authoritative afterward.
> e.g. "One-shot copy from the dev store into the new production store; the target is canonical after the run."

## Prerequisites

List what must exist before the move: the target provisioned and reachable, the schema in
place on it, credentials/access, and any tool or driver the copy needs.

## Cutover steps

Give the ordered procedure to run the migration end to end: prepare the target, move the
data, then smoke-test against the new store. Keep steps copy-pasteable and idempotent where
possible.

## Verification

State how you confirm the move succeeded: counts match per entity, no data corruption,
identity/keys are consistent, and core flows work against the new store.
> e.g. "Compare record counts per entity and exercise one critical end-to-end flow after the copy."

## Rollback

Describe how to abandon the migration safely: which side stays authoritative if the cutover
fails, how to revert, and what to archive (never overwrite or discard the source until the
target is proven).
