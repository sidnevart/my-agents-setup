# claude-engineer

A lean Claude Code setup for Kotlin/Go backend engineers.

Claude acts as an experienced colleague: helps you think, decompose, and form decisions. You write the code — you're responsible for it.

---

## Structure

This folder maps directly to `.claude/` in any project:

```
claude-engineer/          →   project/.claude/
├── CLAUDE.md                 # auto-loaded by Claude Code
├── settings.json             # hooks configuration
├── commands/                 # slash commands — auto-discovered
│   ├── plan.md               # → /plan
│   ├── review.md             # → /review
│   ├── debug.md              # → /debug
│   └── explain.md            # → /explain
├── rules/                    # load manually per session
│   ├── kotlin.md
│   └── go.md
└── README.md
```

Slash commands work automatically after copying — Claude Code reads `.claude/commands/plan.md` when you type `/plan`.

---

## Setup

Copy into any project:

```sh
cp -r claude-engineer/. path/to/project/.claude/
```

If the project already has a `.claude/CLAUDE.md`, append a short context block at the top:

```markdown
Project: auth-service
Stack: Kotlin + Spring Boot
Rules: see rules/kotlin.md
```

The base rules in `CLAUDE.md` stay unchanged.

---

## What's here

| File | Role | Loaded |
|------|------|--------|
| `CLAUDE.md` | Core contract — role, response rules, task protocol | Always (auto) |
| `settings.json` | Hooks: permission sound + post-edit reminder | Always (auto) |
| `commands/plan.md` | `/plan` — think through a task, no code | On `/plan` |
| `commands/review.md` | `/review` — parse PR comment, form your position | On `/review` |
| `commands/debug.md` | `/debug` — hypotheses and direction | On `/debug` |
| `commands/explain.md` | `/explain` — draft explanation for your reviewer | On `/explain` |
| `rules/kotlin.md` | Kotlin naming, coroutines, Spring Boot rules | Load once per session |
| `rules/go.md` | Go naming, errors, goroutines, HTTP rules | Load once per session |

### Hooks

Two hooks in `settings.json`:
- **Notification** → plays a sound when Claude needs your permission (useful when you're in another window)
- **PostToolUse Edit\|Write** → prints `[review] check changes and run tests locally` after every file edit — reinforces that you own the code

To disable either hook: remove the relevant block from `settings.json`.

---

## Usage

**Think through a task:**
```
/plan add idempotency key handling to the payment processor
```

**Work through a PR comment:**
```
/review
> "This will break under concurrent requests — you're not protecting the map access"
```

**Debug something:**
```
/debug
goroutine leak: workers not terminating after context cancel
[paste relevant code]
```

**Prepare to explain a decision:**
```
/explain
[paste the function or pattern you need to justify to your reviewer]
```

**Load language rules at session start:**
```
Load rules/go.md — working on a Go service today
```

---

## Token budget

| What | Tokens | When |
|------|--------|------|
| `CLAUDE.md` | ~250 | always in context |
| Each command file | ~120–150 | only when invoked |
| `rules/kotlin.md` or `rules/go.md` | ~200 | once per session |
| Minimal session | ~250 | |
| Active session with commands | ~600–650 | |

Language rules are intentionally kept out of the default context — load them only when working on a project that needs them.
