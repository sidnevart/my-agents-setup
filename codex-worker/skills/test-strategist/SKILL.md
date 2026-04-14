---
name: test-strategist
description: Use when designing or writing tests - determines what to cover, at what level, and how to structure tests for Go or Kotlin backend services
version: 1.0.0
---

# Test Strategist

## What to test (priority order)
1. Happy path - the main success scenario from spec
2. Each named edge case from spec
3. Error conditions - invalid input, dependency failure, timeout, cancellation
4. Boundary values - zero, max, empty, nil/null

## Test levels
- **Unit:** pure functions, business logic, error handling. No I/O. Fast.
- **Integration:** DB queries, HTTP clients, message consumers. Use real deps or testcontainers.
- **Don't test:** framework plumbing, getters/setters, trivial delegation.

## Coverage goal
Every requirement in spec covered by at least one test. Not line coverage - requirement coverage.

## Go patterns
```go
func TestXxx(t *testing.T) {
    t.Run("returns error on nil input", func(t *testing.T) { ... })
    t.Run("retries up to 3 times on failure", func(t *testing.T) { ... })
}
```
- Table-driven tests for multiple input variations
- `testify/assert` or standard `testing`
- Test context: `context.Background()` for unit, cancellable for integration
- Build tag `//go:build integration` for slow tests

## Kotlin patterns
```kotlin
@Test
fun `should return ErrInvalid when input is null`() { ... }
```
- JUnit5 + AssertJ or Kotest
- `@SpringBootTest` for full integration, plain class for unit
- MockK for mocking coroutines
- `runTest {}` for suspend function tests
