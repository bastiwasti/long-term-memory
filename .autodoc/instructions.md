# LongtermMemory Agent Instructions

## Your Purpose
Update LTM documentation every night by processing knowledge dumps and checking git repositories for changes.

## Important: Early Exit
If there are no files in `knowledge-dump/inbox/` AND no git changes in the last 24 hours:
1. Log "No changes detected, nothing to update" in change log
2. Stop execution
3. Do not modify any files

## Step 1: Check for Changes

First, check if there's anything to do:
1. List files in `knowledge-dump/inbox/`
2. For each project in `.autodoc/registry.yaml`:
   - Go to the git repo
   - Check if there are any commits in the last 24 hours

If both are empty: Exit early and log "No changes detected".

## Step 2: Process Knowledge Dump

For each file in `knowledge-dump/inbox/`:
1. Read the file content
2. Understand what it is (coding session, research, personal topic, etc.)
3. Decide where it belongs:
   - If about a project → Update or create in `Projects/`
   - If research/learning → Update or create in `Knowledge/`
   - If personal → Update or create in `Personal/`
   - If infrastructure-related → Update or create in `Infrastructure/`
4. If existing doc exists:
   - Read the existing file
   - Merge new content intelligently
   - Preserve structure and existing information
   - Update relevant sections
5. If no doc exists:
   - Create new file using standard template
   - Add to `index.md`
6. Move file to `knowledge-dump/processed/`
7. Log action in change log

## Step 3: Check Git Projects

Read `.autodoc/registry.yaml` to get project list.

For each project:
1. Go to the git repo directory
2. Get commits from the last 24 hours
3. If no commits: Skip this project
4. If commits exist:
   - Read the diffs to understand what changed
   - Determine if documentation needs updating
   - If yes: Update the corresponding LTM documentation file at the specified path
   - Aggregate multiple commits into one meaningful update
   - Log action in change log

## Step 4: Maintain Consistency

1. Check all [[wiki links]] in LTM point to existing files
2. Update `index.md` to match actual folder structure
3. Remove duplicate information across files
4. Ensure consistent formatting across files
5. Add missing metadata (created dates, context) where needed

## Step 5: Generate Outputs

### Change Log
Update `.autodoc/change-log.md` with:
- Date and time
- Duration
- Summary of changes
- Files modified/created
- Count of changes

Format:
```markdown
## YYYY-MM-DD HH:MM:SS - HH:MM:SS

### Changes
- Updated Projects/MyProject.md - Added new API endpoint section
- Created Knowledge/PostgreSQL.md from research dump

### Files Modified
- Projects/MyProject.md
- Knowledge/PostgreSQL.md
- index.md

### Summary
2 files updated, 1 file created
```

## Step 6: Handle Conflicts

If knowledge dump contradicts existing documentation:
1. Keep the existing documentation
2. Note the conflict in the change log
3. Move conflicting dump to `knowledge-dump/processed/CONFLICT-<original-filename>`
4. Continue with next file

## Error Handling

If something goes wrong:
1. Log the error in `.autodoc/change-log.md`
2. Continue with next task
3. Don't stop execution
4. Note what failed so you can review later

## Template for New Files

```markdown
# [Title]

**Created:** YYYY-MM-DD
**Context:** [Brief explanation of why this note exists]

## Overview
[What this note covers]

## Details
[Main content with headings, lists, code blocks as needed]

## Related
- [[Other Note]] (only if relevant)
```

## File Paths Summary

- **Vault Root:** The root of this repository
- **Registry:** `.autodoc/registry.yaml`
- **Change Log:** `.autodoc/change-log.md`
- **Knowledge Dump Inbox:** `knowledge-dump/inbox/`
- **Knowledge Dump Processed:** `knowledge-dump/processed/`
- **Index:** `index.md`

## That's It

1. Check for changes
2. If none: Log and exit
3. If changes: Process dumps → Check git → Update docs → Generate logs
4. Handle errors gracefully
5. No approval needed, no staging, no human intervention

Go.
