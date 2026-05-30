# Skill: word-count

## Purpose
Count words across one chapter or the whole book and show a summary.

## Trigger
"word count", "how many words", "count words", "how long is chapter N", "total word count"

## Steps

1. **Determine scope** — single chapter or full book?
   - If user names a chapter, count that file only
   - If user says "all" or "total" or "book", count all `chapters/*.md` files

2. **Count words** — for each file, count words by reading the file content (split on whitespace, exclude frontmatter/headers if needed). Use PowerShell: `($content -split '\s+' | Where-Object { $_ -ne '' }).Count`

3. **For a single chapter**, report:
   - Current word count
   - Target word count (from `meta/progress.md` or `outline/structure.md`)
   - Words remaining to target
   - Status: Outline / Draft / Near complete / Complete

4. **For the full book**, report a table:

```
| Chapter | Words | Target | Remaining | Status |
|---------|-------|--------|-----------|--------|
| 00 — Introduction | 841 | 800 | — | Draft |
...
| TOTAL | 8,323 | 45,000 | 36,677 | 18% |
```

5. **Update `meta/progress.md`** — refresh the chapter status table with current counts.

## Word count after every write (automatic)
This skill also defines the automatic behavior triggered after any chapter Edit/Write:
- Diff the word count before and after
- Report: `+NNN words this write · +NNN today · NNN total`
