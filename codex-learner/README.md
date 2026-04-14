# codex-learner

A Codex setup for learning while doing real engineering work.

Codex acts as a learning coach and technical reviewer. You stay responsible for understanding the task, choosing the approach, and writing the code. Codex fills knowledge gaps, asks questions, points at risks, and helps improve your own solution.

---

## Structure

```
codex-learner/
|-- .codex-plugin/plugin.json           # Codex plugin manifest
|-- commands/
|   |-- learn.md                        # /learn
|   |-- unstuck.md                      # /unstuck
|   |-- review-solution.md              # /review-solution
|   `-- reflect.md                      # /reflect
|-- skills/
|   `-- learning-buddy/SKILL.md         # role contract
`-- README.md
```

---

## Usage

**Start a task in learning mode:**
```
/learn add idempotency key handling to the payment processor
```

**Get unstuck without receiving a full solution:**
```
/unstuck
I think the race is around the cache write, but I do not understand where the lock belongs.
```

**Review your own plan or code:**
```
/review-solution
[paste your approach, diff, or function]
```

**Turn the task into durable learning:**
```
/reflect
We finished the idempotency change. Help me extract what I should remember.
```

Use this setup when the goal is learning plus delivery. Use `codex-worker` when the goal is autonomous execution.
