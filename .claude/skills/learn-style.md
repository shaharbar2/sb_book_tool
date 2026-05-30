# Skill: learn-style

## Purpose
Extract the author's voice and writing style from sample text, then save it as a reusable style guide.

## Trigger
User pastes writing samples and says things like "learn my style", "this is how I write", "here are some examples of my writing".

## Steps

1. **Read existing style guide** — check if `meta/style-guide.md` exists. If it does, read it first so you're adding to it, not replacing.

2. **Analyze the samples** — extract patterns across these dimensions:
   - **Sentence length & rhythm** — short punchy? long complex? mix?
   - **Tone** — formal/informal, personal/authoritative, dry/warm
   - **First person usage** — uses "I"? "we"? avoids it?
   - **Paragraph length** — dense blocks or short bursts?
   - **Transitions** — how does the author move between ideas?
   - **Vocabulary level** — technical jargon comfort, preferred terms
   - **Use of examples** — abstract principles followed by concrete stories?
   - **Opinions** — does the author take strong stances or hedge?
   - **What to avoid** — clichés, filler words, patterns the author dislikes

3. **Write `meta/style-guide.md`** — structured document with a section per dimension above. Include 1-2 quoted examples from the sample for each rule.

4. **Save to memory** — save key style rules to the auto-memory system so they persist across sessions.

5. **Confirm** — tell the user what style rules were extracted and ask if anything is missing or wrong.

## Output format for style-guide.md

```markdown
# Writing Style Guide

## Voice & Tone
[description + example quote]

## Sentence & Paragraph Rhythm
[description + example quote]

## Use of Personal Experience
[description + example quote]

## Technical Language
[description + example quote]

## Opinions & Stance
[description + example quote]

## Things to Avoid
[list]
```
