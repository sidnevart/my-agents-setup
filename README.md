# my-agents-setup

Three Claude Code plugins for backend engineers working in Kotlin and Go.

| Plugin | Role |
|--------|------|
| `claude-engineer` | Engineering buddy — think through tasks, handle reviews, debug |
| `claude-onboard` | Codebase explorer — builds a structured map, then Q&A |
| `claude-worker` | Autonomous pipeline — spec → plan → code → tests → review with gates |

---

## Install as plugins (global, works across all projects)

```sh
git clone git@github.com:sidnevart/my-agents-setup.git
cd my-agents-setup
```

Install individually:

```sh
claude plugin validate ./claude-engineer && claude plugin install ./claude-engineer
claude plugin validate ./claude-onboard  && claude plugin install ./claude-onboard
claude plugin validate ./claude-worker   && claude plugin install ./claude-worker
```

Or all at once:

```sh
for p in claude-engineer claude-onboard claude-worker; do
  claude plugin validate ./$p && claude plugin install ./$p
done
```

Installed plugins are available globally — no need to copy anything into individual projects.

---

## Install manually (copy into a specific project)

If you prefer project-level setup instead of global plugins:

```sh
# pick one
cp -r claude-engineer/. path/to/project/.claude/
cp -r claude-onboard/.  path/to/project/.claude/
cp -r claude-worker/.   path/to/project/.claude/
```

Then optionally add project context at the top of `.claude/CLAUDE.md`:

```markdown
Project: auth-service
Stack: Kotlin + Spring Boot
```

---

## What's inside each plugin

### claude-engineer
Engineering buddy for Kotlin/Go. Helps you think, not think for you.

```
commands/   /plan  /review  /debug  /explain
skills/     kotlin  go
hooks/      post-edit reminder + permission sound
```

Docs: [claude-engineer/README.md](claude-engineer/README.md)

---

### claude-onboard
Reads a codebase and produces a structured report. Switches to Q&A after.

```
commands/   /onboard  /explore  /process
skills/     codebase-mapper  process-mapper  ownership-mapper
hooks/      permission sound
```

Docs: [claude-onboard/README.md](claude-onboard/README.md)

---

### claude-worker
Autonomous dev pipeline with a gate after every stage.

```
commands/   /work  /spec  /breakdown  /implement
skills/     spec-writer  spec-reviewer  task-planner  code-reviewer  test-strategist
hooks/      gate reminder on stop + permission sound
artifacts/  .claude/worker/spec.md  plan.md  tasks.md
```

Docs: [claude-worker/README.md](claude-worker/README.md)
