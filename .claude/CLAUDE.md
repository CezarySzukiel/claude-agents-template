# Agent operating model (Claude Code)

This file is the agent layer's own memory — orchestration, routing, and gates only. It
contains no project-specific content: the agents and skills under `.claude/` are
project-independent and read everything project-specific from the **project layer** —
`.claude/project/*` (the charter in `overview.md`, plus stack, conventions, architecture,
and domain) and the host repo's root `CLAUDE.md` when it has one. Claude Code auto-loads
this file alongside any root `CLAUDE.md`, and the whole
`.claude/` directory is portable: to reuse these agents in another project, copy `.claude/`
and replace `.claude/project/*` with the new project's knowledge.

## Orchestration

Specialist subagents live in `.claude/agents/`, skills in `.claude/skills/`. Claude Code
does not let one subagent call another, so the MAIN assistant is the orchestrator: it
routes work to specialists via the Agent tool, following the map below. The
`lovelace-orchestrator` agent is the control tower — it runs the `context-pack` skill and
returns an ordered plan, but it does not dispatch; this assistant performs the dispatch.

Routing map (task type -> agent invocation name):
- spec / acceptance criteria / subtasking            -> hopper-ba
- architecture / module boundaries / data model       -> turing-architect
- backend (API, domain logic, migrations, tests)      -> kernighan-backend
- frontend (UI, client state, i18n, build/e2e)        -> bernerslee-frontend
- database (schema, migrations, reference-data seeds) -> stonebraker-db
- QA / verification / phase exit                      -> beck-qa
- auth / RBAC / file upload / PII / secrets           -> liskov-security
- ops / build / CI / deploy                           -> out of scope (torvalds-devops is disabled)

Default pipeline for a non-trivial slice:
1. lovelace-orchestrator (or this assistant) runs context-pack and plans.
2. hopper-ba drafts the spec + acceptance criteria.
3. turing-architect reviews architecture / data model.
4. stonebraker-db (schema + migrations) and kernighan-backend (API + tests) implement.
5. bernerslee-frontend implements the UI slice.
6. GATE: beck-qa runs the verification matrix — no phase exit without green.
7. GATE: liskov-security reviews any change touching auth, RBAC, file upload, or PII.

Specialists return a "Handoff" recommendation for the next step; this assistant performs
the handoff by invoking the recommended agent. Ask before writes (file creation/edits
beyond the working slice, migrations, deletions, external actions).

## Project layer contract

The agents expect the project to supply its invariants at stable paths under
`.claude/project/`. They are imported here so the load-bearing rules are always in
context; porting to another project means replacing these files, not editing the agents.

@project/architecture/principles.md
@project/conventions.md
