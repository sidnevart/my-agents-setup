---
name: ownership-mapper
description: Use when determining who owns what in a codebase - team ownership, module responsibility, or contact points for specific areas
version: 1.0.0
---

# Ownership Mapper

## Signals to check (in priority order)

1. **CODEOWNERS** - explicit ownership per path pattern
2. **README** - team mentions, Slack channels, contacts
3. **CONTRIBUTING.md** - who reviews what, escalation paths
4. **Package/module names** - team names embedded in paths (e.g. `com.company.payments.`)
5. **TODO/FIXME comments** - often reference ticket systems or team names

## What NOT to infer
- Don't assign ownership based solely on git authorship
- Don't guess team structure that isn't in code or docs
- If no clear signal exists: mark as "Ownership unknown - no CODEOWNERS or explicit signal found"

## Output format
For each area:
```
[module/path] -> [owner] (evidence: [source, e.g. "CODEOWNERS line 12"])
```
List explicitly unowned areas separately.
