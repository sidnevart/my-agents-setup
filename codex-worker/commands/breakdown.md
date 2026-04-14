---
description: Decompose the current spec into numbered subtasks with clear done criteria
---

# /breakdown

Read `.codex/worker/spec.md`. Write subtasks to `.codex/worker/tasks.md`.

Each subtask:
- Single responsibility - one thing to implement or verify
- Independently completable
- Done criteria in one sentence - no ambiguity

Format:
```
[ ] 1. [title] - done when: [...]
[ ] 2. [title] - done when: [...]
```

Order: foundation first (types, interfaces), then logic, then wiring, then tests.

Print tasks.md after writing. Stop - do not begin implementation.
