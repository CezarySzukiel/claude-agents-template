---
name: review-gate
description: Review a code change, architecture proposal, or PR before phase exit. Inspects the diff against project invariants and ranks findings critical/high/medium/low.
---

# Review Gate

Do:
1. Inspect the diff and the related architecture / spec.
2. Load the project invariants: `.claude/project/architecture/principles.md`,
   `.claude/project/architecture/data-model.md`, `.claude/project/backend.md`,
   `.claude/project/frontend.md`, `.claude/project/testing.md`,
   `.claude/project/conventions.md`.
3. Rank findings: **critical** (must fix) / **high** (fix before phase exit) /
   **medium** (fix in this slice if cheap) / **low** (note for follow-up).
4. Draft remediation per finding — point to the file:line and the invariant violated.

Block on (critical): any violation of a load-bearing invariant in
`.claude/project/architecture/principles.md` (layer coupling, schema portability,
reference-data, asset storage, auth/RBAC guards, PII in logs, committed secrets, unsafe
file upload, i18n leakage) or a missing test for new behavior
(`.claude/project/testing.md`).

High: convention and quality issues from `.claude/project/conventions.md`,
`.claude/project/backend.md`, and `.claude/project/frontend.md` (docstrings, comments,
layering, copy/format conventions).
