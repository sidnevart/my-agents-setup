# codex-worker

A Codex setup for autonomous development with human review gates.

Codex acts as a senior engineer running a structured pipeline: spec -> review -> plan -> breakdown -> implementation -> tests -> review. It stops after every stage for human approval before continuing.

---

## Structure

```
codex-worker/
|-- .codex-plugin/plugin.json            # Codex plugin manifest
|-- commands/
|   |-- work.md                          # /work
|   |-- spec.md                          # /spec
|   |-- breakdown.md                     # /breakdown
|   `-- implement.md                     # /implement <id>
|-- skills/
|   |-- autonomous-engineer/SKILL.md     # role contract
|   |-- spec-writer/SKILL.md
|   |-- spec-reviewer/SKILL.md
|   |-- task-planner/SKILL.md
|   |-- code-reviewer/SKILL.md
|   `-- test-strategist/SKILL.md
`-- README.md
```

---

## Usage

**Full pipeline:**
```
/work add rate limiting to the API gateway - 100 req/min per client, return 429 with Retry-After header
```

Stages with gates:
```
Stage 1: Spec          -- GATE --
Stage 2: Spec review   -- GATE --
Stage 3: Plan          -- GATE --
Stage 4: Breakdown     -- GATE --
Stage 5: Code          -- GATE --
Stage 6: Tests         -- GATE --
Stage 7: Test run      -- GATE --
Stage 8: Self-review   -- GATE: done --
```

At each gate: review the output, then type `continue` to proceed.
You can give feedback. Codex revises and re-gates before moving on.

**Spec only:**
```
/spec add idempotency key support to POST /payments
```

**Decompose current spec:**
```
/breakdown
```

**Implement a specific subtask:**
```
/implement 3
```

---

## Artifacts

State is saved to `.codex/worker/` in your project:

| File | Contents |
|------|----------|
| `spec.md` | Formal requirements |
| `plan.md` | Implementation plan with rationale |
| `tasks.md` | Subtask checklist `[TODO / IN_PROGRESS / DONE]` |

If a session is interrupted, Codex reads these files and resumes from the last incomplete stage.
