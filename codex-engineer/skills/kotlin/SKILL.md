---
name: kotlin
description: Use when working with Kotlin backend code - naming conventions, coroutines, Spring Boot patterns, and anti-patterns to flag during review or planning
version: 1.0.0
---

# Kotlin Backend Rules

## Naming
- Functions: camelCase verbs - `findUserById`, `processPayment`
- Data classes: nouns, immutable by default
- Extension functions: keep close to usage, not in global `util` files

## Coroutines
- Prefer `Flow` over callbacks for streams
- `CoroutineScope` tied to lifecycle - never `GlobalScope`
- Propagate `CoroutineContext` explicitly through service layer
- `runBlocking` is test-only

## Error handling
- Sealed classes for domain errors, not exception hierarchies
- `Result<T>` at integration boundaries (external APIs, DB)
- Never `catch (e: Exception) {}` without logging or rethrowing

## Spring Boot
- Constructor injection over `@Autowired` field injection
- `@Transactional` at service layer, not controller
- One responsibility per `@Service` class

## Flag these
- `Thread.sleep()` inside a coroutine -> should be `delay()`
- `lateinit var` for dependencies -> prefer constructor injection
- Mutable shared state across coroutines -> use `StateFlow` or actor
