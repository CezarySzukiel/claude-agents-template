---
name: phase-exit
description: Local gate before closing a phase. Green checks + clean diff. No external handoff.
---

# Phase Exit

Do:
1. Run the project's full verification matrix (`.claude/project/testing.md`,
   `.claude/project/ops.md`) — migrations clean on a fresh DB, backend tests green with the
   coverage gate met, lint + type checks clean, frontend build + lint clean, e2e green on
   the touched flow(s).
2. Inspect the diff: it should be one logical slice, not sprawl across area boundaries.
3. Confirm the project's load-bearing invariants hold across the diff
   (`.claude/project/architecture/principles.md`).
4. Produce a short report.

Output:
- `status`: `pass` / `blocked`
- `green`: list of checks that passed (with commands)
- `gaps`: list of blocking items with file:line and which invariant or check failed
- `follow_ups`: optional non-blocking notes for the next slice
