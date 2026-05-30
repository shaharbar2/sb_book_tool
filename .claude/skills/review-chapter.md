# Skill: review-chapter

## Purpose
Review a chapter draft for quality, style compliance, structural completeness, and missing content.

## Trigger
"review chapter N", "check this chapter", "give feedback on chapter", "what's missing in chapter N"

## Steps

1. **Read the chapter** — read the full chapter file.

2. **Read the style guide** — read `meta/style-guide.md` if it exists.

3. **Read the outline** — check `outline/structure.md` for what this chapter is supposed to cover.

4. **Evaluate across these dimensions:**

   ### Structure
   - Does the chapter have a clear opening thesis?
   - Does it follow a logical flow?
   - Does the ending land the point or just stop?

   ### Style compliance
   - Does the voice match `meta/style-guide.md`?
   - Flag any sections that sound generic, over-formal, or unlike the author
   - Flag filler phrases or hedging language the style guide says to avoid

   ### Content gaps
   - List all remaining `[ ]` markers with a note on what's needed
   - Flag any sections that make claims without a concrete example or story
   - Flag any sections that feel thin (under ~150 words for a major section)

   ### Consistency
   - Any contradictions with other chapters (if you have context)?
   - Terms used inconsistently?

5. **Report format:**

```
## Review: Chapter N — Title

### What's working
[2-3 specific strengths]

### Style notes
[specific lines or sections that drift from the style guide]

### Content gaps
- [ ] Section X: needs a personal story
- [ ] Section Y: needs a code example
[etc.]

### Structure suggestions
[if any]

### Overall
[1-2 sentence verdict + recommended next action]
```
