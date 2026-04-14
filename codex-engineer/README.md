# codex-engineer

A lean Codex setup for Kotlin/Go backend engineers.

Codex acts as an experienced colleague: helps you think, decompose, and form decisions. You write the code unless you explicitly ask Codex to show or implement code.

---

## Structure

```
codex-engineer/
|-- .codex-plugin/plugin.json     # Codex plugin manifest
|-- commands/                     # slash commands
|   |-- plan.md                   # /plan
|   |-- review.md                 # /review
|   |-- debug.md                  # /debug
|   `-- explain.md                # /explain
|-- skills/
|   |-- engineer-buddy/SKILL.md   # role contract
|   |-- kotlin/SKILL.md           # Kotlin backend rules
|   `-- go/SKILL.md               # Go backend rules
`-- README.md
```

---

## Usage

**Think through a task:**
```
/plan add idempotency key handling to the payment processor
```

**Work through a PR comment:**
```
/review
> "This will break under concurrent requests - you're not protecting the map access"
```

**Debug something:**
```
/debug
goroutine leak: workers not terminating after context cancel
```

**Prepare to explain a decision:**
```
/explain
[paste the function or pattern you need to justify to your reviewer]
```

For persistent project-level guidance, add an `AGENTS.md` file to the target repository. Keep this plugin focused on reusable commands and skills.
