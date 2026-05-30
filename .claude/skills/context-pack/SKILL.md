---
name: context-pack
description: Compact context setup before planning, coding, or review. Loads only what is needed from the project layer and surfaces conflicts with project invariants.
---

# Context Pack

Do:
1. Load the project layer in priority order:
   - the project charter — root `CLAUDE.md` (if present) and `.claude/project/overview.md`.
   - `.claude/project/architecture/*.md` — load-bearing invariants.
   - the relevant module guide (`.claude/project/backend.md` / `.claude/project/frontend.md`)
     and `.claude/project/conventions.md`.
   - only the relevant code paths.
2. Use `context7` for framework / library documentation.
3. Confirm the request fits the project's scope (`.claude/project/architecture/modules.md`).
   Skip anything outside it.
4. Return: `scope`, `sources`, `assumptions`, `missing_context`.

Stop if:
- A module / area boundary is ambiguous (which area owns this?).
- A data-model implication is unclear (missing FK target, two areas collapsed into one).
- The request conflicts with a load-bearing invariant in
  `.claude/project/architecture/principles.md`.
- The request looks outside the project's scope.
