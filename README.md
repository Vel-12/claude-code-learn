# claude-code-learn

A structured learning bootcamp engine for [Claude Code](https://claude.ai/code). Turns Claude into a personal tutor that teaches any topic through managed `.md` files — like a Jupyter notebook but in markdown.

## What It Does

When you say `/learn python`, the plugin:

1. **Probes your level** — asks what you already know
2. **Researches a complete curriculum** — uses web search to build a dependency-ordered topic tree
3. **Creates a managed folder structure** — organized modules and topic files
4. **Teaches progressively** — writes notes section by section (never dumps everything at once)
5. **Includes hands-on exercises** — inline practice blocks where you write your answers
6. **Reviews your work** — evaluates your solutions and provides detailed feedback in the file
7. **Tracks your progress** — maintains a curriculum checklist and session log

At completion, you have a **well-organized study guide** you can revise and share.

## Example Output Structure

```
learning/python/
  CURRICULUM.md              # Full topic tree with [ ]/[x] checkboxes
  PROGRESS.md                # Session log, hands-on scorecard, stats
  01-foundations/
    01-syntax-basics.md      # Notes + hands-on exercises
    02-data-types.md
    03-control-flow.md
  02-functions/
    01-defining-functions.md
    02-scope-and-closures.md
  03-data-structures/
    01-lists.md
    02-dictionaries.md
  ...
```

Each topic file follows the **Guided Notebook** format:

```markdown
# Dictionaries

> **Module:** Data Structures | **Topic:** 2 of 5 | **Status:** In Progress

---

**TL;DR:** A **dictionary** stores **key-value pairs** with **O(1)** lookup...

---

## Why Does This Exist?

<pain point that motivates the concept>

---

## How It Works

<progressive notes with bold terms, code blocks, tables>

---

## Pitfalls

| Mistake | What Happens | Fix |
|---------|-------------|-----|

---

## Hands-On #1

**Task:** Build a word frequency counter...

<!-- HANDS-ON-START -->

> Write your answer below this line.

<!-- HANDS-ON-END -->

**Review:** _Pending — tell me when you're done._
```

## Installation

### Option 1: Via Marketplace (Recommended)

```bash
# Add this repo as a marketplace
claude plugin marketplace add https://github.com/<your-username>/claude-code-learn

# Install the plugin
claude plugin install claude-code-learn@claude-code-learn
```

### Option 2: Manual Install

Clone this repo and copy the skills to your Claude Code config:

```bash
git clone https://github.com/<your-username>/claude-code-learn.git
cp -r claude-code-learn/skills/* ~/.claude/skills/
```

## Commands

| Command | Description |
|---------|-------------|
| `/learn <topic>` | Start a new bootcamp — probes level, builds curriculum, begins teaching |
| `/learn-next` | Teach the next topic in the curriculum |
| `/learn-review` | Review your hands-on work and provide feedback |
| `/learn-status` | Show progress, stats, and what to do next |

## Workflow

```
/learn python
  --> Probes your level
  --> Researches curriculum via web search
  --> Creates folder structure + CURRICULUM.md + PROGRESS.md
  --> Presents curriculum for your approval
  --> Starts teaching topic 1

(read the notes in the .md file, ask questions)

"continue" or "next"
  --> Appends next section to the topic file

(when hands-on block appears, write your answer in the file)

/learn-review
  --> Reads your work, writes detailed feedback inline

/learn-next
  --> Moves to next topic, researches it, starts teaching

/learn-status
  --> Shows progress across the entire bootcamp
```

## How It Works

- **`.md` files as shared state** — the agent writes notes, you write answers, the agent reviews. Everything lives in the file.
- **Progressive teaching** — notes are written section by section, not dumped all at once. Each section builds on the previous.
- **Web research** — the agent searches the internet for the best articles, tutorials, and explanations before writing each topic.
- **Hands-on blocks** — marked with `<!-- HANDS-ON-START/END -->` HTML comments. You write your answer between the markers. The agent reviews inline.
- **Progress tracking** — `CURRICULUM.md` tracks what's done with checkboxes. `PROGRESS.md` logs sessions and scores hands-on work.
- **Adaptive depth** — beginner gets first-principles explanations; intermediate skips basics; advanced gets challenges and trade-offs.

## Design Principles

- **Formal notes style** — clean, scannable, like polished study notes. Not chatty.
- **Bold key terms** on first use
- **Tables** for comparisons and pitfalls
- **Horizontal rules** between sections
- **Analogies** only for complex topics (never for simple ones)
- **Pain-first teaching** — shows you *why* a concept exists before *what* it is
- **Pitfalls included** — common mistakes shown explicitly
- **Sources cited** — articles and blogs used to research each topic are listed

## Contributing

PRs welcome. If you have ideas for improving the teaching format, curriculum generation, or review system, open an issue.

## License

MIT
