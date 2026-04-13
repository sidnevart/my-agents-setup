# claude-onboard

A Claude Code setup for exploring unfamiliar codebases and processes.

Claude acts as a codebase archaeologist: reads everything, builds a structured map, then answers questions against it. Never modifies code.

---

## Structure

```
claude-onboard/          →   project/.claude/
├── CLAUDE.md                # role: researcher, report-first, Q&A after
├── settings.json            # permission sound hook
├── commands/
│   ├── onboard.md           # /onboard — full exploration + report
│   ├── explore.md           # /explore <topic> — deep dive into one area
│   └── process.md           # /process <name> — map a dev process
└── skills/
    ├── codebase-mapper/     # auto-loaded when mapping repo structure
    ├── process-mapper/      # auto-loaded when mapping processes
    └── ownership-mapper/    # auto-loaded when determining ownership
```

---

## Setup

```sh
cp -r claude-onboard/. path/to/project/.claude/
```

---

## Usage

**Full codebase exploration:**
```
/onboard
```
Produces `.claude/onboard-report.md`, then enters Q&A mode.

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
