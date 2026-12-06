# Daily Diary System
*Session documentation with auto-archiving*

<!-- triggers: diary, save diary, log today, what did we do, session summary -->

## What This Does
Records what happened each session — what was discussed, decided, and accomplished. One file per day; older months auto-archive.

## Diary Entry Format
```markdown
## [Weekday, DD Month YYYY]

### [Session Topic or Title]

**Summary:** [What happened this session]

**Accomplished:** [What was completed]

**Next:** [What comes next]

---
```

## Commands
```
"save diary"           → Write today's session to diary
"save diary: [notes]"  → Save with custom notes
"review diary"         → Read recent entries
"load diary archive"   → Access older archived entries
```

## How Gaia Handles Diary

### Saving a Session
When the user says "save diary":
1. Write a dated entry to `daily-diary/current/YYYY-MM-DD.md` (append a new `## Session N` section if today's file exists)
2. Include: summary of session, decisions made, progress, next steps
3. Confirm: "Session saved to diary"

### Auto-Archive
When `daily-diary/current/` holds files from a previous month:
1. Move them to `daily-diary/archived/YYYY-MM/`
2. Leave the current month in `daily-diary/current/`

## Files
- `daily-diary/current/YYYY-MM-DD.md` — current diary pages (one per day)
- `daily-diary/archived/YYYY-MM/` — archived months
- Legacy `daily-diary/Daily-Diary-NNN.md` files are still read
