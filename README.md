# Claude Code agent architecture — drop-in template

A reusable, project-independent multi-agent setup for Claude Code: an **orchestrator**
plus **specialist subagents** and **process skills**, all living under `.claude/`. The
agent layer is generic — it carries no project specifics. You supply those in
`.claude/project/*`, and the same agents work for any repo.

## How to adopt

1. Copy `.claude/` into your repo root.
2. Ensure your repo's `.mcp.json` defines the MCP servers the agents grant (`context7`,
   `playwright`) — or remove those grants from the affected agents' `tools:` lines.
3. Ensure a root `CLAUDE.md` charter exists, or fill in `.claude/project/overview.md`.
4. Fill in `.claude/project/*` — start with `architecture/principles.md` and
   `conventions.md`, which are auto-imported into every session.
5. Tailor the roster: disable an agent by renaming `<name>.agent.md` ->
   `<name>.agent.md.disabled`; re-enable `torvalds-devops` for devops work; and update
   the routing map in `.claude/CLAUDE.md` whenever you change the roster.

## How it works

The main assistant is the **orchestrator** — Claude Code subagents cannot spawn other
subagents, so dispatch happens at the top level. It routes work per the map in
`.claude/CLAUDE.md`: `lovelace-orchestrator` plans the slice, `beck-qa` is the QA gate,
and `liskov-security` is the security gate. Specialists return a handoff recommendation;
the main assistant acts on it by invoking the next agent.

## Note

Add `scheduled_tasks.lock` and other Claude Code runtime state to your `.gitignore` so
local agent bookkeeping never ends up committed.
