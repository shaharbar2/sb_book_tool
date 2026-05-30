# Book Writing Helper

A general-purpose AI-assisted book writing environment.

## Project Structure

```
chapters/          — chapter drafts (00-introduction.md, 01-chapter-name.md, ...)
outline/           — structure.md (chapter list), synopsis.md
meta/
  style-guide.md   — author's voice and tone rules
  milestones.md    — phases, deadlines, word targets
  progress.md      — dashboard: today / week / total, chapter statuses
  raw/             — original unedited pastes (NEVER modify these)
  ideas.md         — loose ideas and notes
```

## Rules

### 1. Preserve Raw Text
When the user pastes raw content (voice dictation, notes, blog posts), ALWAYS save the original unedited version to `meta/raw/<chapter-slug>.md` before doing anything else. Never overwrite an existing raw file — append with a dated section header instead.

### 2. Word Count After Every Write
After every Edit or Write to a chapter file, always report:
- Words added this submission
- Words added today (running today total)  
- New running book total

Count words by splitting on whitespace. Update `meta/progress.md` after reporting.

### 3. `[ ]` Markers in Outlines
Use `[ ]` in chapter outlines to mark sections the author still needs to fill in — personal stories, specific examples, code snippets, anecdotes. When reviewing, flag all unfilled `[ ]` items.

### 4. Style-Aware Writing
If `meta/style-guide.md` exists, all chapter edits and drafts must respect it. Read it before writing any chapter content.

### 5. Remember the Author
On first use, save book metadata and author identity to memory:
- Book title, target length, deadline
- Author background and purpose
- Writing pace targets

### 6. Weekly Check-In Prompt
When the user mentions it's a Sunday or asks for a weekly check-in:
1. Update `meta/progress.md`
2. Show which chapters have unfilled `[ ]` markers
3. Ask: "Which `[ ]` items can you fill this week from memory or experience?"

## Skills

Run these with `/skill <name>` or describe what you want:

| Skill | Trigger phrases |
|-------|----------------|
| `learn-style` | "learn my style", "here's my writing", "this is how I write" |
| `book-structure` | "set up the book", "plan chapters", "break down the structure" |
| `ingest-raw` | "here's raw text", "I dictated this", "import this blog post" |
| `review-chapter` | "review chapter", "check this chapter", "give feedback" |
| `word-count` | "word count", "how many words", "count words" |
| `progress` | "update progress", "show progress", "how am I doing" |
