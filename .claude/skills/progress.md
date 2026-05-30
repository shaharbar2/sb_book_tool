# Skill: progress

## Purpose
Update and display the writing progress dashboard.

## Trigger
"update progress", "show progress", "how am I doing", "progress report", "weekly check-in"

## Steps

1. **Count all chapters** — read every `chapters/*.md` file and count words.

2. **Read current `meta/progress.md`** — get the previous total to calculate today's delta.

3. **Read `meta/milestones.md`** — get targets and deadlines to compute pace.

4. **Calculate:**
   - Words added today (current total minus last recorded total)
   - Words added this week (sum of daily log since last Sunday)
   - Book total
   - Pages (estimate: 250 words/page)
   - Daily pace needed to hit deadline on time
   - Whether the author is on pace, ahead, or behind

5. **Update `meta/progress.md`** with:

```markdown
# Progress Tracker

**Last updated:** YYYY-MM-DD  
**Target:** ~N words / ~N pages  
**Deadline:** YYYY-MM-DD (N weeks remaining)

## Dashboard

| Period | Words Written | Target | |
|--------|--------------|--------|-|
| Today | NNN | 430 | ✓/✗ |
| This week | NNN | 3,000 | on pace/behind |
| This month | NNN | 12,000 | on pace/behind |
| **Book total** | **NNN** | **45,000** | **N%** |

**Pages:** ~N / N  
**Daily pace needed:** ~N words/day

## Writing Log

| Date | Added | Running Total | Chapters touched |
|------|-------|---------------|-----------------|
[append new row]

## Chapter Status

| Chapter | Status | Words | Target | Remaining |
[full table]
```

6. **Report to user** — show the dashboard summary inline (don't make them open the file).

7. **Weekly check-in extras** (if it's Sunday or user explicitly asks):
   - List all chapters with remaining `[ ]` markers
   - Ask: "Which `[ ]` items can you fill this week from memory or experience?"
   - Suggest which chapter to focus on based on deadline proximity
