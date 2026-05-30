# Skill: ingest-raw

## Purpose
Take raw unedited text (voice dictation, typed notes, blog posts, talks) and slot it into the right chapter — preserving the original.

## Trigger
"here's raw text", "I dictated this", "import this blog post", "here are my notes", user pastes a large block of unformatted text

## Steps

1. **Preserve the original first** — before anything else, save the raw text verbatim to `meta/raw/`. 
   - Filename: `meta/raw/<chapter-slug>.md` (e.g. `meta/raw/03-how-to-plan.md`)
   - If file exists, append with a header: `## Raw Input — [date] — [source type]`
   - Source types: `voice dictation`, `typed notes`, `blog post`, `talk transcript`, `other`
   - Never edit the raw file after saving.

2. **Identify the chapter** — read `outline/structure.md` (if it exists) and determine which chapter this content belongs to. If unclear, ask the user.

3. **Read the target chapter** — read the current chapter file to understand what's already there and what the outline structure is.

4. **Clean and slot the content:**
   - Fix obvious typos from voice dictation (capitalize sentences, fix homophones)
   - Preserve the author's voice — do NOT paraphrase or improve
   - Find the right section(s) in the chapter outline and insert the content
   - If the content spans multiple sections, split it appropriately
   - Remove filled `[ ]` markers where content has been added
   - If content doesn't fit any existing section, add a new section

5. **Report what was done:**
   - Which chapter and sections were updated
   - Raw file saved to path
   - Word count delta (words added / new chapter total)
   - Any `[ ]` markers remaining in that chapter

## Important rules
- NEVER improve or rewrite the author's words beyond fixing dictation artifacts
- If the content is a blog post, note at the top of the raw file: `Source: blog post — [title if known]`
- If the raw text references other chapters, note those cross-references but don't act on them
