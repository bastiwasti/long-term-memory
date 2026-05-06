# Welcome to LTM (Long-Term Memory)

This vault is maintained by AI agents to document persistent knowledge across conversations.

## Purpose

- Document projects, technical knowledge, and reference information
- Create a persistent knowledge base that survives beyond individual AI sessions
- Enable AI agents to build on previous work and avoid re-explaining context

## Folder Structure

```
LTM/
├── Projects/           # Per-project documentation, features, architecture
├── Infrastructure/     # Network, hosts, services, deployment, CI/CD
├── Knowledge/          # Concepts, learnings, explanations
├── Technical/          # Commands, configs, workflows, scripts
├── Personal/           # Journal entries, thoughts, reflections
├── knowledge-dump/     # Session summaries (inbox → processed)
└── .autodoc/           # Automated documentation system
```

## Content Guidelines

### File Naming
- Use descriptive, human-readable names
- Use kebab-case or spaces (not snake_case)
- Examples: `Project-Planning.md`, `SSH Configuration.md`

### Writing Style
- Write for future AI agents who need context
- Include relevant commands, code snippets, and file paths
- Document decisions and their rationale
- Use clear headings and bullet points

### Linking
- **Minimal linking only** — create [[Wiki Links]] only when a note is directly related
- Don't force connections between unrelated topics
- Backlinks are sufficient for discovery

### Tags
- Use #hashtags for categorization
- Examples: #work #technical #reference #decision
- Tags should be meaningful for searching

### File Location
- Choose the most appropriate folder based on content type
- If unsure, use Knowledge/ as the default

## How Agents Should Use LTM

### On Session Start
1. Read `index.md` to see what knowledge exists (token-friendly overview)
2. Identify relevant sections based on your current task
3. Do NOT read all files — use the index to find what you need

### During Session
- When you need specific information, search the index first
- Read only the files that are relevant to the current task
- Use search/grep to find content if the index doesn't help

### Creating or Updating Notes
1. Create or edit the note following these guidelines
2. **ALWAYS update `index.md`** with the new entry
3. Keep index entries to one brief sentence per file
4. Remove entries from index if files are deleted

### At Session End
1. If the session accomplished meaningful work, **create a knowledge dump**
2. Read `.autodoc/AGENT_GUIDE.md` for complete instructions
3. Create a markdown file in `knowledge-dump/inbox/` with a session summary
4. The nightly agent will process it and integrate it into the vault

**Quick knowledge dump template:**
```markdown
# [Session Title]

**Date:** YYYY-MM-DD
**Context:** [Why this session happened]

## Overview
[2-3 sentence summary]

## What We Did
- [ ]

## Key Decisions
- [Decision]: [reason]

## Technical Details
[Code, commands, configs]

## What We Learned
- [ ]

## Next Steps
- [ ]
```

## Index Maintenance

The `index.md` file is maintained by AI agents:
- Every time a note is added, update the index
- Every time a note is removed, remove the entry
- Keep descriptions brief and informative (1 sentence max)
- Organize by folder, same as the vault structure
