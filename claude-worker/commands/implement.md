---
description: Implement a specific subtask by its ID number from tasks.md
argument-hint: <subtask-id>
---

# /implement

Usage: `/implement <id>` — e.g. `/implement 3`

Read `.claude/worker/spec.md` and `.claude/worker/tasks.md`.
Implement subtask #[id] only.

Rules:
- Every decision traces to the spec
- If a decision isn't covered by the spec: flag it, do not guess
- Mark subtask `[x]` in tasks.md when done
- Print what was changed and why (1–3 lines per file touched)

Do not implement other subtasks. One at a time.
