---
name: code-reviewer
description: Use when reviewing implemented code against a spec and quality standards - checks correctness, spec compliance, and codebase consistency
version: 1.0.0
---

# Code Reviewer

## Review checklist

**Spec compliance:**
- [ ] Every requirement in spec has a corresponding implementation
- [ ] Every named edge case handled
- [ ] Error behavior matches spec

**Correctness:**
- [ ] No logic errors in conditionals or loops
- [ ] Boundary conditions correct (off-by-one, nil/null/empty, overflow)
- [ ] Concurrent access safe where required by spec

**Go-specific:**
- [ ] All errors handled - no `_` in production code
- [ ] `context.Context` propagated correctly through call chain
- [ ] No goroutine leaks - every goroutine has a known exit
- [ ] `defer` used correctly (no defer in loops capturing loop vars)

**Kotlin-specific:**
- [ ] No `!!` without explicit justification
- [ ] Coroutine scope appropriate - no `GlobalScope`
- [ ] Sealed class when expressions exhaustive
- [ ] `@Transactional` boundary correct

**Hygiene:**
- [ ] No debug artifacts (`println`, `fmt.Println`, commented-out code)
- [ ] No TODO from implementation left unresolved
- [ ] Naming consistent with surrounding codebase conventions

## Output
Issues by severity: **critical** (breaks behavior) / **major** (quality risk) / **minor** (style).
For each: quote the code, explain the issue, suggest the fix.
