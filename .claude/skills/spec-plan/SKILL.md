---
name: spec-plan
description: Turn a feature request into an in-session spec with acceptance criteria and subtasks routed by owner agent. No external tracker, no committed markdown — output lives in plan mode and TodoWrite.
---

# Spec Plan

Do:
1. Read the feature description + root `CLAUDE.md` and the relevant `.claude/project/*`
   (especially `architecture/`) to ground the spec.
2. Confirm the request fits the project's scope (`.claude/project/architecture/modules.md`).
   Flag anything out of scope.
3. Produce, in this order:
   - **Story** — one paragraph in user-value terms.
   - **Acceptance criteria** — given / when / then bullets. Cover the happy path,
     validation failure, and auth-guard expectations.
   - **Data-model impact** — new tables/columns, FKs, reference-data seeds, and the
     enum-vs-seeded-table decision; keep the schema within the project's portability target
     (`.claude/project/architecture/data-model.md`).
   - **Subtasks by owner agent** — turing-architect (architecture), stonebraker-db
     (schema/migration), kernighan-backend (API + tests), bernerslee-frontend (UI + i18n),
     beck-qa (tests), liskov-security (auth/RBAC/upload/PII).
   - **Verification plan** — which checks prove it green (`.claude/project/testing.md`).
4. Output lives in plan mode + TodoWrite. Do not create files unless the user asks.
