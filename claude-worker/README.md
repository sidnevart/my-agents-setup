# claude-worker

A Claude Code setup for autonomous development with human review gates.

Claude acts as a senior engineer running a structured pipeline: spec → review → plan → breakdown → implementation → tests → review. Stops after every stage for human approval before continuing.

---

## Structure

```
claude-worker/           →   project/.claude/
├── CLAUDE.md                # pipeline, gate protocol, artifact paths
├── settings.json            # permission sound + gate reminder on stop
├── commands/
│   ├── work.md              # /work — full pipeline
│   ├── spec.md              # /spec — spec only
│   ├── breakdown.md         # /breakdown — subtask decomposition only
│   └── implement.md         # /implement <id> — one subtask
└── skills/
    ├── spec-writer/         # formal spec from task description
    ├── spec-reviewer/       # spec completeness and consistency check
    ├── task-planner/        # subtask decomposition with done criteria
    ├── code-reviewer/       # code review against spec + quality
    └── test-strategist/     # test design for Go/Kotlin services
```

---

## Setup

```sh
cp -r claude-worker/. path/to/project/.claude/
```

---

## Usage

**Full pipeline:**
```
/work add rate limiting to the API gateway — 100 req/min per client, return 429 with Retry-After header
```

Stages with gates:
```
Stage 1: Spec          ── GATE ──
Stage 2: Spec review   ── GATE ──
Stage 3: Plan          ── GATE ──
Stage 4: Breakdown     ── GATE ──
Stage 5: Code          ── GATE ──
Stage 6: Tests         ── GATE ──
Stage 7: Test run      ── GATE ──
Stage 8: Self-review   ── GATE: done ──
```

At each gate: review the output, then type `continue` to proceed.
You can give feedback — Claude revises and re-gates before moving on.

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

State is saved to `.claude/worker/` in your project:

| File | Contents |
|------|---------|
| `spec.md` | Formal requirements |
| `plan.md` | Implementation plan with rationale |
| `tasks.md` | Subtask checklist `[TODO / IN_PROGRESS / DONE]` |

If a session is interrupted, Claude reads these files and resumes from the last incomplete stage.

---

## Gate protocol

After each stage Claude prints:
```
── GATE: [stage name] complete ──
```
Then stops. Trigger words to continue: `continue`, `proceed`, `go`.
