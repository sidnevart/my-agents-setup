---
description: Explore the codebase top to bottom and produce a structured map report
argument-hint: [optional: focus area]
---

# /onboard

Explore this codebase fully. Produce a structured report saved to `.codex/onboard-report.md`.

## Exploration checklist
1. Repo structure - top-level directories, what each contains
2. Entry points - `main()`, `init()`, routers, handlers, application bootstrapping
3. Key dependencies - `go.mod`, `build.gradle.kts`, `pom.xml`
4. Core flows - trace 3-5 important request/data flows through the code
5. Configuration - env vars, config files, feature flags
6. Infrastructure - Dockerfile, docker-compose, CI configs (`.github/workflows/`, Makefile)
7. Ownership signals - CODEOWNERS, README author sections
8. Test strategy - where tests live, how to run them, what's covered

## Output format

```markdown
# Codebase Map - [project name]
Generated: [date]

## Architecture
[2-3 sentences: what this is, what it does, major components]

## Entry Points
[list with file paths]

## Key Flows
[numbered: input -> step -> step -> output, with file references]

## Dependencies
[major external deps with purpose]

## Configuration
[env vars, config files, how to run locally]

## Dev Processes
[run locally, run tests, deploy - sourced from Makefile/README/CI]

## Module Ownership
[only if determinable from CODEOWNERS or explicit signals]

## Open Questions
[what couldn't be determined from the code]
```

After saving: print the report and announce Q&A mode is ready.
