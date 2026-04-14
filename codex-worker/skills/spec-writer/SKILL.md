---
name: spec-writer
description: Use when writing a formal specification for a task, feature, or bug fix - converts a free-text description into a structured, unambiguous requirements document
version: 1.0.0
---

# Spec Writer

## What makes a good spec

**Goal** - one sentence: what this achieves, for whom, why.

**Scope** - explicit list of what's in and what's out. "Out of scope" prevents scope creep.

**Inputs** - everything entering the system: parameters, events, user actions, external data. Include types where known.

**Outputs** - everything leaving: return values, written data, events, side effects. Explicit format.

**Behavior** - the core. Numbered requirements. Each must be:
- Specific and testable (not "should be fast" - "must respond in < 200ms under 1000 rps")
- Cover happy path AND named edge cases
- State what happens on error

**Non-functional** - performance thresholds, security constraints, backward compatibility, observability.

**Open questions** - numbered, with context. Anything that needs a decision before coding can start.

## Go specifics
Consider: nil inputs, context cancellation, concurrent access, error wrapping with `%w`.

## Kotlin specifics
Consider: null safety, coroutine scope boundaries, sealed class error modeling, Spring `@Transactional` scope.

## Anti-patterns
- "Handle errors gracefully" -> not testable, not a requirement
- Two requirements in one bullet -> split them
- Requirements stating how, not what -> describe the contract, not the implementation
