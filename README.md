# Claude Code Template

A ready-to-use template repository with all the essentials for working effectively with
[Claude Code](https://claude.ai/code) — the AI coding assistant from Anthropic.

## What's included

```
.
├── CLAUDE.md                          # Main project context (loaded every session)
├── .claude/
│   ├── settings.json                  # Permissions & hooks
│   └── skills/
│       ├── review/        /review     — structured PR code review
│       ├── security-review/ /security-review — OWASP-based security audit
│       ├── init/          /init       — auto-generate CLAUDE.md from codebase
│       ├── plot-refine/   /plot-refine — notebook plot refinement with spec-first workflow
│       └── deploy-check/  /deploy-check — pre-deploy go/no-go checklist
├── .mcp.json.template                 # MCP server config template (rename & fill in)
├── .gitignore                         # Prevents committing secrets & local config
└── README.md
```

## Quick start

### 1. Use this template

Click **Use this template** on GitHub, or clone it:

```bash
git clone https://github.com/krastegar/claude-code-template.git my-project
cd my-project
```

### 2. Fill in CLAUDE.md

Open `CLAUDE.md` and replace every `[EDIT]` marker with your project's details.
Or let Claude do it for you:

```
/init
```

This skill surveys your repo and auto-populates CLAUDE.md.

### 3. Configure MCP servers (optional)

```bash
cp .mcp.json.template .mcp.json
# Edit .mcp.json with your server details
# .mcp.json is in .gitignore — your tokens stay local
```

### 4. Adjust permissions in `.claude/settings.json`

The default `allow` list covers common read/write operations. Add project-specific
commands you want Claude to run without prompting.

---

## Available Skills (Slash Commands)

| Command | What it does |
|---------|-------------|
| `/review` | Structured PR review with Must Fix / Should Fix / Suggestions |
| `/review <PR#>` | Review a specific GitHub PR |
| `/security-review` | OWASP Top 10 audit of branch changes |
| `/init` | Survey repo and generate a populated CLAUDE.md |
| `/plot-refine` | Spec-first notebook plot modification (no surprise rewrites) |
| `/deploy-check` | Pre-deploy go/no-go checklist |

---

## Key conventions baked in

- **Scope confirmation** — Claude restates what it's about to change before editing.
- **No destructive defaults** — `rm -rf`, force pushes, and direct main/master pushes are denied.
- **Raw data by default** — plot-refine defaults to individual data points, not aggregates.
- **Secrets never committed** — `.mcp.json` and `.env` are gitignored.
- **End-of-session reminder** — a hook reminds you to commit when Claude stops.

---

## Adding an MCP server

```bash
# GitHub (HTTP transport)
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_TOKEN"

# Local filesystem
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /your/path

# List all configured servers
claude mcp list
```

---

## Customising settings.json

### Add a permission
```json
{ "permissions": { "allow": ["Bash(your-command:*)"] } }
```

### Add a hook (e.g. run linter after every file edit)
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": "ruff check $CLAUDE_FILE_PATHS --fix" }]
    }]
  }
}
```

---

## Resources

- [Claude Code docs](https://docs.anthropic.com/claude-code)
- [MCP server registry](https://github.com/modelcontextprotocol/servers)
- [CLAUDE.md best practices](https://docs.anthropic.com/claude-code/memory)
- [Hooks reference](https://docs.anthropic.com/claude-code/hooks)
