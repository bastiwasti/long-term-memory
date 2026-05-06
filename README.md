# Long-Term Memory (LTM)

Persistent AI memory using Obsidian vaults, MCP, and nightly documentation agents.

**The problem:** AI coding assistants (Claude Code, opencode, Cursor, etc.) start every session from scratch. They forget your architecture, your decisions, your infrastructure, your debugging history. You re-explain the same context over and over.

**LTM fixes this** by giving your AI agent a persistent knowledge base it reads on startup and writes to on exit.

## How It Works

```
Session Start                    During Session                Session End
┌──────────────┐                ┌──────────────┐              ┌─────────────────┐
│ AI reads     │                │ AI reads and │              │ AI writes       │
│ index.md     │───────────────>│ writes vault │─────────────>│ knowledge dump  │
│ for context  │                │ on demand    │              │ to inbox/       │
└──────────────┘                └──────────────┘              └────────┬────────┘
                                                                        │
                                                                        v
                                                              ┌─────────────────┐
                                                              │ Nightly Agent   │
                                                              │ processes dump  │
                                                              │ updates docs    │
                                                              └─────────────────┘
```

**Three components:**

1. **Obsidian Vault** — Markdown files organized by category (Projects, Infrastructure, Knowledge, Technical, Personal)
2. **MCP Server** — Lets your AI agent read/write the vault directly during sessions via [MCPVault](https://github.com/bitbonsai/mcpvault)
3. **Nightly Agent** — Processes knowledge dumps, monitors git repos, and keeps documentation up to date automatically

## Folder Structure

```
LTM/
├── index.md                      ← Token-friendly overview (read this first)
├── welcome.md                    ← Guidelines for AI agents
├── Projects/                     ← Per-project documentation
├── Infrastructure/               ← Network, hosts, services, deployment
├── Knowledge/                    ← Concepts, learnings
├── Technical/                    ← Commands, configs, workflows
├── Personal/                     ← Journal, thoughts
├── knowledge-dump/
│   ├── inbox/                    ← Drop session summaries here
│   └── processed/                ← Processed dumps (auto-managed)
└── .autodoc/
    ├── instructions.md           ← Nightly agent instructions
    ├── AGENT_GUIDE.md            ← How to create knowledge dumps
    ├── registry.yaml             ← Projects to monitor for changes
    └── change-log.md             ← What the nightly agent changed
```

## Quick Start

### 1. Set up the vault

Use this repo as a template, or clone it:

```bash
git clone https://github.com/bastiwasti/long-term-memory.git ~/ltm-vault
```

Open the folder in [Obsidian](https://obsidian.md) (optional, but recommended for browsing).

### 2. Configure MCP for opencode

Add this to `~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "obsidian": {
      "type": "local",
      "command": [
        "npx",
        "@bitbonsai/mcpvault@latest",
        "/path/to/your/ltm-vault"
      ],
      "enabled": true
    }
  }
}
```

This gives opencode access to 14 vault tools (read, write, search, move notes, etc.).

### 3. Add the CLAUDE.md snippet

Add this to your global `~/.claude/CLAUDE.md` or project-level `CLAUDE.md`:

```markdown
## Long-Term Memory (LTM)

Persistent knowledge vault at `/path/to/your/ltm-vault/`.

**On session start:** Read the vault's `index.md` to understand what knowledge exists. Read only relevant files — do not consume the entire vault.

### Structure
```
/path/to/your/ltm-vault/
  index.md                  ← Start here — token-friendly overview of all content
  Projects/                 ← Per-project documentation
  Infrastructure/           ← Network, hosts, services, deployment, CI/CD
  Knowledge/                ← Concepts, learnings
  Technical/                ← Commands, configs, workflows
  Personal/                 ← Journal entries, thoughts
  knowledge-dump/inbox/     ← Drop session summaries here for nightly processing
  .autodoc/registry.yaml    ← Projects registered for auto-documentation
```

### Knowledge Dump (at session end)

If the session produced meaningful decisions, fixes, or learnings that aren't derivable from code alone — create a dump file at:
`/path/to/your/ltm-vault/knowledge-dump/inbox/<topic>-YYYY-MM-DD.md`

**Template:**
```markdown
# [Session Title]

**Date:** YYYY-MM-DD
**Context:** Why this session happened

## Overview
2-3 sentence summary

## What We Did
- ...

## Key Decisions
- [Decision]: [reason]

## Technical Details
[Code, commands, configs]

## What We Learned
- ...

## Next Steps
- ...
```

**When to dump:** Non-obvious fixes, architectural decisions, deployment lessons, anything that would take time to re-derive next session.
```

### 4. (Optional) Set up the nightly agent

The nightly agent processes knowledge dumps and monitors your git repos to keep documentation current. See `.autodoc/instructions.md` for the full agent prompt.

You can run it manually or schedule it with cron:

```bash
# Every night at 3 AM
0 3 * * * cd /path/to/your/ltm-vault && opencode run --prompt "You are the LongtermMemory agent. Read .autodoc/instructions.md and execute all steps."
```

To register projects for auto-documentation, add them to `.autodoc/registry.yaml`:

```yaml
projects:
  - name: "My Project"
    path: "/path/to/ltm-vault/Projects/My Project.md"
    repo: "/path/to/my-project-repo"
```

## How AI Agents Use LTM

### On Session Start
1. Read `index.md` to see what knowledge exists
2. Identify relevant sections based on the current task
3. Read only the files needed — don't consume the entire vault

### During Session
- Search for specific information using MCP tools
- Read/write notes on demand
- Update documentation as things change

### On Session End
- If meaningful work was done, create a knowledge dump in `knowledge-dump/inbox/`
- The nightly agent processes it and integrates it into the vault

## MCP Tools Available

Via [MCPVault](https://github.com/bitbonsai/mcpvault), your AI agent gets these tools:

| Category | Tools |
|----------|-------|
| Read | `read_note`, `read_multiple_notes`, `list_directory`, `search_notes`, `get_frontmatter`, `get_notes_info`, `get_vault_stats` |
| Write | `write_note`, `patch_note`, `update_frontmatter` |
| Manage | `delete_note`, `move_note`, `move_file`, `manage_tags`, `list_all_tags` |

## Philosophy

- **Token-efficient:** The `index.md` provides a 1-line-per-file overview so the AI only reads what it needs
- **Write-optimized for AI:** Markdown with YAML frontmatter, wiki links, hashtags — formats AI agents handle well
- **Self-maintaining:** The nightly agent keeps docs current without manual effort
- **Obsidian-compatible:** Use Obsidian for browsing/searching your vault as a human

## License

MIT
