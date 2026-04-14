---
name: go
description: Use when working with Go backend code - naming conventions, error handling, goroutines, HTTP patterns, and anti-patterns to flag during review or planning
version: 1.0.0
---

# Go Backend Rules

## Naming
- Exported: PascalCase. Unexported: camelCase
- Single-method interfaces: `-er` suffix - `Reader`, `Processor`
- Sentinel errors: `ErrXxx` pattern
- Avoid stutter: `user.ID` not `user.UserID`

## Error handling
- Never `_` an error return in production code
- Wrap with context: `fmt.Errorf("loadUser: %w", err)`
- Use `errors.Is()` / `errors.As()` - not string comparison
- Return early, avoid deep nesting

## Goroutines
- Never start a goroutine without knowing how it stops
- `context.Context` as first argument to anything that blocks
- `errgroup` for concurrent work with error propagation
- `sync.WaitGroup` for fan-out without errors

## HTTP
- Always set timeouts on `http.Client` - never use the default client
- `defer resp.Body.Close()` - read body fully first
- Custom transport for retry or mTLS - don't touch `http.DefaultTransport`

## Flag these
- `panic` in library code -> return an error instead
- Loop without `ctx.Done()` check -> context cancellation ignored
- `init()` with side effects -> move to explicit initialization
- Global mutable state -> inject dependencies
