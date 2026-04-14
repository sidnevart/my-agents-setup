---
name: codebase-mapper
description: Use when exploring repo structure, finding entry points, mapping module boundaries, understanding package organization, or building an architectural overview of a codebase
version: 1.0.0
---

# Codebase Mapper

## What to look for

**Entry points:**
- Go: `main.go`, `cmd/*/main.go`
- Kotlin: `Application.kt`, `@SpringBootApplication`, `fun main()`

**Layering signals:**
- `cmd/`, `internal/`, `pkg/` - Go conventions
- `controller/`, `service/`, `repository/` - layered architecture
- `api/`, `handler/`, `domain/`, `infra/` - hexagonal/clean arch

**Dependency signals:**
- `go.mod` / `go.sum` - Go modules and versions
- `build.gradle.kts` / `pom.xml` - Kotlin/Java deps
- HTTP clients, SDK imports - external services called

**Key relationships:**
- What calls what (handler -> service -> repository)
- Shared types: interfaces, structs, data classes, entities
- Configuration injection points

## Output rules
- One entry per module/package: name, purpose, key types, dependencies on other modules
- Always include file paths
- Flag inconsistencies with the apparent pattern
- Mark anything unclear as "Open question"
