---
name: task-planner
description: Use when decomposing a spec into concrete, ordered, independently implementable subtasks with clear done criteria
version: 1.0.0
---

# Task Planner

## Decomposition principles

**Size:** each subtask completable in one focused session. Not "implement auth" - break into: model, storage, handler, middleware, tests.

**Order:** dependencies before dependents.
- Types/interfaces before implementations
- Core logic before edge cases
- Integration wiring after unit logic is stable
- Tests after each logical unit (or end of pipeline if agreed)

**Done criteria:** one sentence, unambiguous.
- Bad: "implement retry logic"
- Good: "wrap `HttpClient.Do()` with retry loop - max 3 attempts, exponential backoff, idempotent methods only - done when unit test covers retry count and backoff interval"

## Go decomposition pattern
1. Define types and interfaces
2. Implement core function
3. Wire into handler/service layer
4. Error handling and edge cases
5. Tests

## Kotlin decomposition pattern
1. Define domain model / sealed error classes
2. Implement service logic
3. Repository / integration layer
4. Controller / handler wiring
5. Tests
