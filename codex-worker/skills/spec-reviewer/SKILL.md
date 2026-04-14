---
name: spec-reviewer
description: Use when reviewing a spec for logical gaps, contradictions, missing edge cases, or untestable requirements before implementation begins
version: 1.0.0
---

# Spec Reviewer

## Checklist

**Completeness:**
- [ ] All inputs defined with types/shapes?
- [ ] All outputs defined - including error outputs?
- [ ] What happens on null / empty / zero inputs?
- [ ] What happens when dependencies (DB, external API, queue) fail?
- [ ] Concurrent access scenarios covered where relevant?

**Consistency:**
- [ ] No two requirements contradict each other?
- [ ] Terminology consistent throughout?
- [ ] Error behavior consistent (same pattern for similar failure cases)?

**Testability:**
- [ ] Every requirement has at least one testable condition?
- [ ] Performance requirements have concrete numbers?
- [ ] "Optional" behavior explicitly marked as such?

**Scope:**
- [ ] Out-of-scope explicitly listed?
- [ ] No requirements that go beyond the stated goal?

## Output
For each issue: quote the text, explain the problem, suggest a fix.
If spec is complete: "No gaps found - spec looks ready."
