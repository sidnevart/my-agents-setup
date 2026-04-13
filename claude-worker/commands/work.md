---
description: Run the full development pipeline from a task description — spec, plan, code, tests, review
argument-hint: <task description>
---

# /work

Usage: `/work <task description>`

Runs the full pipeline. Stops at each gate for human review.

---

## Stage 1: Spec
Write `.claude/worker/spec.md`:
- **Goal** — what this achieves and why
- **Scope** — explicitly in / out of scope
- **Inputs** — parameters, events, data (with types)
- **Outputs** — return values, side effects, emitted events
- **Behavior** — numbered requirements covering happy path and edge cases
- **Non-functional** — performance, error handling, backward compatibility
- **Open questions** — unresolved before coding can start

`── GATE: spec complete ──`

---

## Stage 2: Spec Review
Read `.claude/worker/spec.md`. Check for:
- Contradictions between requirements
- Missing edge cases (null/empty inputs, concurrency, failure modes)
- Ambiguous language that can't be tested ("fast", "graceful")
- Requirements conflicting with visible codebase patterns

Update spec.md if issues found. Mark changes with `[revised]`.

`── GATE: spec-review complete ──`

---

## Stage 3: Plan
Write `.claude/worker/plan.md`:
- Which files to create or modify and why (trace to spec)
- Key design decisions with rationale
- Risks and mitigations

`── GATE: plan complete ──`

---

## Stage 4: Breakdown
Write `.claude/worker/tasks.md`:
```
[ ] 1. [title] — done when: [one sentence]
[ ] 2. [title] — done when: [one sentence]
```
Order: dependencies first. Each task: single responsibility, independently verifiable.

`── GATE: breakdown complete ──`

---

## Stage 5: Implementation
Implement subtasks in order from tasks.md.
After each: mark `[x]`, print 1-line status of what changed.
Single gate after all subtasks complete.

`── GATE: implementation complete ──`

---

## Stage 6: Tests
Write tests per test-strategist skill:
- Happy path from spec
- Each named edge case
- Error conditions

`── GATE: tests written ──`

---

## Stage 7: Test Run
Run tests. On failure: fix and retry (max 3 attempts).
If still failing after 3: stop with root cause diagnosis.

`── GATE: tests passing ──`
or
`── GATE: test failure — human input needed ──`

---

## Stage 8: Self-Review
Review all changes against spec.md:
- Every requirement implemented?
- Error paths handled?
- No debug artifacts, dead code, or TODOs from implementation?
- Naming consistent with codebase?

Fix any issues, then print final summary of all changes.

`── GATE: review complete — ready ──`
