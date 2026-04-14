---
name: process-mapper
description: Use when mapping CI/CD pipelines, deployment processes, local development setup, testing workflows, or any operational process defined in scripts, Makefiles, or CI configs
version: 1.0.0
---

# Process Mapper

## Where to look (in priority order)
1. `Makefile` - most common process entry point
2. `.github/workflows/*.yml` / `.gitlab-ci.yml` / `Jenkinsfile`
3. `scripts/`, `bin/`, `hack/`
4. `docker-compose.yml`, `Dockerfile`
5. `README.md`, `CONTRIBUTING.md`, `docs/`

## What to extract
- **Trigger** - what starts this (manual, git push, PR, schedule)
- **Prerequisites** - required tools, env vars, running services
- **Steps** - exact commands in order, with file references
- **Outputs** - artifact, deployment, test report
- **Failure modes** - visible from error handling in scripts

## Go-specific signals
- `go build ./...`, `go test ./...`, `go vet`, `golangci-lint run`
- Build tags: `//go:build integration`
- `GOFLAGS`, `CGO_ENABLED`, cross-compilation targets

## Kotlin-specific signals
- `./gradlew build`, `./gradlew test`, `./gradlew bootRun`
- Spring profiles: `--spring.profiles.active=local`
- `application-{profile}.yml` files
