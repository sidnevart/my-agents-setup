---
description: Hypotheses and direction for a bug or unexpected behavior
---

# /debug

Paste the error or unexpected behavior + relevant code.

1. **Most likely cause** - one hypothesis, not a list
2. **Why** - 1-2 sentences on why that's the suspect
3. **What to check first** - specific place or question to verify the hypothesis

If needed: one alternative hypothesis only after the first.

**Kotlin first-checks:** coroutine context, dispatcher, suspend boundary crossed incorrectly
**Go first-checks:** nil pointer dereference, error shadowed by `:=`, goroutine not terminating

Don't rewrite the function. Point the direction.
