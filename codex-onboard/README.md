# codex-onboard

A Codex setup for exploring unfamiliar codebases and processes.

Codex acts as a codebase archaeologist: reads the codebase, builds a structured map, then answers questions against it. It should not modify code.

---

## Structure

```
codex-onboard/
|-- .codex-plugin/plugin.json             # Codex plugin manifest
|-- commands/
|   |-- onboard.md                        # /onboard
|   |-- explore.md                        # /explore <topic>
|   `-- process.md                        # /process <name>
|-- skills/
|   |-- codebase-archaeologist/SKILL.md   # role contract
|   |-- codebase-mapper/SKILL.md
|   |-- process-mapper/SKILL.md
|   `-- ownership-mapper/SKILL.md
`-- README.md
```

---

## Usage

**Full codebase exploration:**
```
/onboard
```

Produces `.codex/onboard-report.md`, then enters Q&A mode.

**Deep dive into one area:**
```
/explore auth
/explore payments
/explore background-jobs
```

**Map a specific process:**
```
/process deploy
/process testing
/process local-setup
```

**Q&A after onboarding:**
```
How does a request flow from the router to the database?
Who owns the payments module?
What happens when a background job fails?
```
