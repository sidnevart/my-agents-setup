---
description: Deep dive into a specific area of the codebase (auth, payments, database, cache, etc.)
argument-hint: <topic>
---

# /explore

Usage: `/explore <topic>`

Examples: `auth`, `payments`, `database`, `cache`, `notifications`, `background-jobs`, `api`

Deep dive into the specified area only:

1. Find all code related to this topic (search by keywords, package names, file patterns)
2. Map the full call chain from entry point to storage/external dependency
3. Identify key interfaces, structs/classes, and their relationships
4. Note error handling patterns in this area
5. List visible edge cases (special conditions, guards, TODOs, FIXMEs)
6. Identify dependencies on other areas of the codebase

Output: structured section with file:line references throughout. No guessing - mark anything unclear as "Open question".
