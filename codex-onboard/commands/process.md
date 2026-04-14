---
description: Map a specific development process (deploy, testing, local-setup, review, monitoring)
argument-hint: <process-name>
---

# /process

Usage: `/process <name>`

Examples: `deploy`, `testing`, `local-setup`, `review`, `monitoring`, `release`, `rollback`

Read all relevant files to reconstruct this process:
- `Makefile`, `scripts/`, `bin/`, `hack/`
- `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Jenkinsfile`
- `README.md`, `CONTRIBUTING.md`, `docs/`
- `docker-compose.yml`, `Dockerfile`

Output format:
1. **Purpose** - what this process achieves
2. **Prerequisites** - tools, env vars, services needed before starting
3. **Steps** - numbered, concrete commands or actions with sources
4. **Common failures** - if visible from error handling in scripts or docs
5. **Ownership** - who runs/maintains this, if determinable
