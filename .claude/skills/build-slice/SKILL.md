---
name: build-slice
description: Implement a feature in a small, tested vertical slice. Use for backend, frontend, database, and ops implementation.
---

# Build Slice

Do:
1. Read existing patterns in the touched area before adding anything new — favor reuse
   over new abstractions.
2. Make the smallest vertical change that delivers the slice, across the stack's layers
   (data/schema -> persistence -> domain logic -> API -> UI -> i18n -> tests). Follow the
   exact layer order, file locations, and rules in `.claude/project/backend.md` and
   `.claude/project/frontend.md`.
3. Plan tests with the feature, enumerated at the start of the slice
   (`.claude/project/testing.md`).
4. Run the project's relevant checks (`.claude/project/testing.md`, `.claude/project/ops.md`).
5. Return changed files + test output.

Honor the project's load-bearing invariants — `.claude/project/architecture/principles.md`
and `.claude/project/conventions.md` are the source of truth (schema-via-migration,
reference-data, asset storage, auth/RBAC guards, no PII in logs, i18n separation,
formatting, coverage gate). Follow them rather than restating them here.
