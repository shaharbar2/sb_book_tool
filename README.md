# sb_book_tool

An AI-assisted book writing environment. Fork it, drop it next to your manuscript, and your AI agent knows exactly how to help you write.

Works with any agent that reads project context: **Claude Code**, **Cursor**, **Windsurf**, **GitHub Copilot Workspace**, **Aider**, or any tool that reads `CLAUDE.md` / `AGENTS.md` style instruction files.

---

## What it does

This repo gives your AI agent a consistent set of rules and skills for writing a book:

| Skill | What it does |
|-------|-------------|
| `learn-style` | Reads your writing samples and extracts your voice into a reusable style guide |
| `book-structure` | Brainstorms your chapter list, writes outlines, sets word targets and milestones |
| `ingest-raw` | Takes raw text (voice dictation, notes, blog posts) and slots it into the right chapter — always preserving the original |
| `review-chapter` | Reviews a chapter for style, structure, gaps, and missing examples |
| `word-count` | Counts words per chapter or across the whole book |
| `progress` | Updates your writing dashboard: today / week / total, pace vs deadline |

Plus automatic rules your agent follows without being asked:
- Raw text is always preserved in `meta/raw/` before editing
- Word count delta is reported after every chapter write
- `[ ]` markers flag sections you still need to fill (stories, examples, code)
- All edits respect your style guide if one exists

---

## Getting started

### 1. Fork and clone

```bash
git clone https://github.com/YOUR_USERNAME/sb_book_tool.git my-book
cd my-book
```

### 2. Open in your AI agent

**Claude Code:**
```bash
claude .
```

**Cursor / Windsurf:** Open the folder. The agent reads `CLAUDE.md` automatically.

**Other agents:** Point your agent at `CLAUDE.md` as the system context file.

### 3. Start your book

Tell your agent:
> "Set up the book. It's about [topic]. My audience is [audience]. Target length [short/medium/long]."

The agent will run through `book-structure`, ask a few questions, and scaffold your entire project.

### 4. Teach it your voice (optional but recommended)

Paste a few paragraphs you've written before — a blog post, an email, anything in your natural voice — and say:
> "Learn my writing style from this."

It saves a `meta/style-guide.md` that all future edits will follow.

---

## Project structure (after setup)

```
my-book/
├── CLAUDE.md                  — agent rules and skill reference
├── chapters/
│   ├── 00-introduction.md
│   ├── 01-chapter-name.md
│   └── ...
├── outline/
│   ├── structure.md           — full chapter list with targets and status
│   └── synopsis.md            — 2-3 paragraph book summary
├── meta/
│   ├── style-guide.md         — your voice and tone rules
│   ├── milestones.md          — phases, deadlines, weekly pace
│   ├── progress.md            — live dashboard
│   ├── ideas.md               — loose notes
│   └── raw/                   — original unedited pastes (never modified)
└── .claude/
    └── skills/                — skill definitions read by Claude Code
```

---

## Using the skills

Skills are instruction files in `.claude/skills/`. Your agent reads them when you reference the skill by name.

**Claude Code** — just describe what you want in natural language, or reference the skill name:
```
"Ingest this raw text I dictated..."
"Review chapter 3"
"Show me progress"
```

**Other agents** — paste the content of the relevant skill file as context, or add the `.claude/skills/` folder to your agent's context window. Each skill is a plain markdown file with clear steps — any agent can follow them.

---

## Adapting for your agent

### Cursor / Windsurf
Rename or copy `CLAUDE.md` to `.cursorrules` or add it to your agent's custom instructions. The skill files work the same way — reference them by pasting or including them in context.

### Aider
```bash
aider --read CLAUDE.md --read .claude/skills/book-structure.md
```

### Any agent with a system prompt
Copy the contents of `CLAUDE.md` into your system prompt. Add individual skill files as needed.

---

## Workflow example

```
You:    "Set up a book about leadership for software engineers, ~45k words, 
         deadline in 3 months."

Agent:  [runs book-structure]
        → writes outline/structure.md, outline/synopsis.md
        → creates chapter stubs with [ ] markers
        → writes meta/milestones.md with weekly pace
        → writes meta/progress.md starting at 0

You:    "Here's how I write:" [pastes blog post]

Agent:  [runs learn-style]
        → extracts voice rules
        → writes meta/style-guide.md

You:    "I dictated some notes for chapter 2:" [pastes raw text]

Agent:  [runs ingest-raw]
        → saves original to meta/raw/02-chapter-name.md
        → cleans up dictation artifacts
        → slots content into chapter, removes [ ] markers filled
        → reports: +412 words · 412 today · 1,847 total

You:    "Review chapter 2"

Agent:  [runs review-chapter]
        → checks style guide compliance
        → lists remaining [ ] gaps
        → gives structural feedback
```

---

## Contributing

Skill ideas, improvements, and ports to other agent formats (`.cursorrules`, Aider, etc.) are welcome. Open an issue or PR.

---

## License

MIT
