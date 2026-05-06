# AI Agent Guide: Using the Knowledge Dump System

## Quick Start

**To dump knowledge from this session:**
```
Create a markdown file in knowledge-dump/inbox/ that summarizes what we accomplished, decisions made, technical details learned, and any other information worth preserving.
```

The nightly agent will process it and integrate it into the vault automatically.

---

## What to Dump

**Dump this session if:**
- We worked on a project and made meaningful progress
- We solved a technical problem worth remembering
- We made architectural or design decisions
- We learned something new and useful
- We created or updated a system
- We documented a process or workflow

**Don't dump this session if:**
- It was just casual conversation
- No technical work was done
- Nothing was learned or decided
- The information is temporary/not useful long-term

---

## How to Create a Knowledge Dump

### Format

```markdown
# [Descriptive Title]

**Date:** YYYY-MM-DD
**Context:** [Brief explanation of why this session happened]

## Overview
[What this session covered in 2-3 sentences]

## What We Did
[Main activities and accomplishments]
- Task 1
- Task 2
- Task 3

## Key Decisions
[Important decisions made and why]
- Decision 1: reason
- Decision 2: reason

## Technical Details
[Technical information worth preserving]
- [Specific details]
- [Commands used]
- [Code snippets]
- [Configuration changes]

## What We Learned
[New knowledge gained]
- [Concept 1]
- [Concept 2]

## Next Steps
[What should happen next]
- [Action item 1]
- [Action item 2]
```

### Where to Put It

**File location:** `knowledge-dump/inbox/`

**File naming:** Use descriptive names like:
- `session-frontend-auth-setup-2026-01-15.md`
- `database-migration-2026-02-20.md`
- `kubernetes-research.md`

---

## What Happens After You Dump

1. **Nightly agent runs:** Reads your file from the inbox
2. **Agent analyzes:** Understands content and determines where it belongs
3. **Integration:** Updates or creates appropriate vault documentation
4. **File moved:** Your dump moves to `knowledge-dump/processed/`
5. **Log updated:** Check `.autodoc/change-log.md` for results

---

## Best Practices

**DO:**
- Be specific and detailed
- Include code snippets and commands
- Explain why decisions were made
- Use clear headings and structure
- Include dates and context

**DON'T:**
- Write vague or generic summaries
- Skip technical details
- Assume future agents will understand context
- Create duplicates of existing information

**Quality Tips:**
- Focus on **what**, **why**, and **how**
- Include **actual code/commands**, not just descriptions
- Document **decisions and their rationale**
- Note **problems encountered and solutions**
- Add **next steps** or TODOs

---

## Need Help?

- `.autodoc/instructions.md` — How the nightly agent processes dumps
- `.autodoc/change-log.md` — See what happened after previous dumps
- `welcome.md` — General vault guidelines
