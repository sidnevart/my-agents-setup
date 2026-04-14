# my-agents-setup

Reusable agent setups for backend engineers working in Kotlin and Go.

| Setup | Role |
|-------|------|
| `claude-engineer` | Engineering buddy - think through tasks, handle reviews, debug |
| `claude-onboard` | Codebase explorer - builds a structured map, then Q&A |
| `claude-worker` | Autonomous pipeline - spec -> plan -> code -> tests -> review with gates |
| `codex-engineer` | Codex engineering buddy for Kotlin/Go planning, review comments, debug, and explanations |
| `codex-learner` | Codex learning buddy - stay responsible for the task while Codex fills knowledge gaps |
| `codex-onboard` | Codex codebase archaeologist for repo maps, process maps, and ownership signals |
| `codex-worker` | Codex gated development pipeline - spec -> review -> plan -> breakdown -> implementation -> tests |

---

## Clone

```sh
git clone git@github.com:sidnevart/my-agents-setup.git
cd my-agents-setup
```

---

## Claude Code Plugins

Install individually:

```sh
claude plugin validate ./claude-engineer && claude plugin install ./claude-engineer
claude plugin validate ./claude-onboard  && claude plugin install ./claude-onboard
claude plugin validate ./claude-worker   && claude plugin install ./claude-worker
```

Or all at once:

```sh
for p in claude-engineer claude-onboard claude-worker; do
  claude plugin validate ./$p && claude plugin install ./$p
done
```

Installed Claude plugins are available globally. Manual project-level setup still works by copying one setup into a project's `.claude/` directory:

```sh
cp -r claude-engineer/. path/to/project/.claude/
cp -r claude-onboard/.  path/to/project/.claude/
cp -r claude-worker/.   path/to/project/.claude/
```

Docs:
- [claude-engineer/README.md](claude-engineer/README.md)
- [claude-onboard/README.md](claude-onboard/README.md)
- [claude-worker/README.md](claude-worker/README.md)

---

## Codex Plugin Bundles

The Codex setups mirror the Claude roles, but use Codex plugin structure:

```text
codex-*/
|-- .codex-plugin/plugin.json
|-- commands/
|-- skills/
`-- README.md
```

Current Codex bundles:

```text
codex-engineer  commands: /plan /review /debug /explain
codex-learner   commands: /learn /unstuck /review-solution /reflect
codex-onboard   commands: /onboard /explore /process
codex-worker    commands: /work /spec /breakdown /implement
```

Codex project artifacts use `.codex/` paths:

```text
.codex/onboard-report.md
.codex/worker/spec.md
.codex/worker/plan.md
.codex/worker/tasks.md
```

Docs:
- [codex-engineer/README.md](codex-engineer/README.md)
- [codex-learner/README.md](codex-learner/README.md)
- [codex-onboard/README.md](codex-onboard/README.md)
- [codex-worker/README.md](codex-worker/README.md)

### Codex installation note

These folders are local Codex plugin bundles. To make them appear in Codex, add a marketplace entry later under repo-local `.agents/plugins/marketplace.json` or user-local `~/.agents/plugins/marketplace.json`, then restart Codex and open the plugin directory.

Because the bundles live at the repo root, a repo-local marketplace can point directly at them:

```json
{
  "name": "my-agents-setup",
  "interface": {
    "displayName": "My Agent Setups"
  },
  "plugins": [
    {
      "name": "codex-engineer",
      "source": {
        "source": "local",
        "path": "./codex-engineer"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Coding"
    },
    {
      "name": "codex-learner",
      "source": {
        "source": "local",
        "path": "./codex-learner"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Coding"
    },
    {
      "name": "codex-onboard",
      "source": {
        "source": "local",
        "path": "./codex-onboard"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Coding"
    },
    {
      "name": "codex-worker",
      "source": {
        "source": "local",
        "path": "./codex-worker"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Coding"
    }
  ]
}
```

For persistent project-specific Codex instructions, use `AGENTS.md` in the target repository. Keep these plugin folders focused on reusable commands and skills.

Claude hooks were not ported directly. Codex hooks are experimental and currently do not map 1:1 to the Claude `Notification` and edit hooks used here.

---

## MCP With Codex

Yes, MCP can be enabled for these Codex setups.

For normal use, configure MCP in Codex config:

```sh
codex mcp add context7 -- npx -y @upstash/context7-mcp
```

Or edit `~/.codex/config.toml` or a trusted project `.codex/config.toml`:

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]

[mcp_servers.figma]
url = "https://mcp.figma.com/mcp"
bearer_token_env_var = "FIGMA_OAUTH_TOKEN"
```

For plugin-bundled MCP, add `.mcp.json` to a `codex-*` folder and add this field to `.codex-plugin/plugin.json`:

```json
{
  "mcpServers": "./.mcp.json"
}
```

I did not add MCP files yet because no concrete MCP servers were selected for these roles.
