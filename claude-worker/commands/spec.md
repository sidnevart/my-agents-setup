---
description: Write a formal spec for a task without planning or implementing
argument-hint: <task description>
---

# /spec

Usage: `/spec <task description>`

Write a formal spec to `.claude/worker/spec.md`. Do not plan or implement.

Sections:
- **Goal** — what this achieves, for whom, why
- **Scope** — explicitly in / out of scope
- **Inputs** — triggers, parameters, data shapes
- **Outputs** — return values, side effects, events emitted
- **Behavior** — numbered requirements. Each: specific, testable, covers happy path and named edge cases
- **Non-functional** — performance numbers, error handling expectations, compatibility
- **Open questions** — unresolved decisions needed before coding

After writing: print the spec. Stop. Do not proceed to planning.
