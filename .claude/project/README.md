# Filling in the project layer

This folder (`.claude/project/*`) is the **only** place to put project-specific knowledge:
stack, conventions, architecture, domain. The agent layer (`.claude/CLAUDE.md`, `agents/`,
`skills/`) is generic and project-independent — it reads everything specific from here. To
adopt these agents in a new project, copy `.claude/` and fill in the files below; do not edit
the agents.

## Fill-in order

1. `architecture/principles.md` and `conventions.md` — **start here.** Both are auto-imported
   every session by `.claude/CLAUDE.md`, so agents always have them in context.
2. `overview.md` — what the project is and who uses it.
3. `backend.md` and `frontend.md` — the two main stacks.
4. `architecture/data-model.md` and `architecture/modules.md` — structure and boundaries.
5. `testing.md`, then `ops.md`.
6. The rest as needed.

## Files

- `architecture/principles.md` — load-bearing invariants the agents must never break.
- `conventions.md` — cross-cutting naming/shape rules applied the same way every time.
- `overview.md` — what the system does, its users, and high-level shape.
- `architecture/data-model.md` — entities, relationships, and how data is stored.
- `architecture/modules.md` — the major modules and what each owns.
- `architecture/repo-layout.md` — where things live in the tree and what goes where.
- `backend.md` — server stack, structure, and how to build/run it.
- `frontend.md` — client stack, structure, and how to build/run it.
- `testing.md` — how tests are organized, run, and what coverage is expected.
- `ops.md` — build, run, environment, and operational basics.
- `deployment-runbook.md` — step-by-step release/rollback procedure.
- `glossary.md` — canonical business and technical terms.
- `integrations.md` — external services and how the system talks to them.
- `open-questions.md` — unresolved decisions and known gaps.
- `migration/README.md` — index of one-off data/schema migration notes.

## Note

Delete any file or section that does not apply to your project, and add your own where the
defaults do not fit.
