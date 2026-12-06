# /ideas for Claude Code

> **This has been replaced by the `memory` skill** in [ethanplusai/skills](https://github.com/ethanplusai/skills), which is [Anywhere's own skill](https://github.com/ethanplusai/anywhere/tree/main/skill). It captures ideas the same way, plus decisions and next steps, and keeps them in [Anywhere](https://anywr.ai) so every agent you use can see them. This repo stays up so existing links keep working, but it won't get updates.

A custom slash command that lets you capture ideas on the fly while working with Claude Code — without breaking your flow.

Think of it like a sticky note for your codebase. You're mid-task, an idea hits you, you type `/ideas build a client portal`, and Claude stashes it and keeps working. No context switch. No lost thought.

The best part: Claude **automatically comes back to your ideas**. It checks them at the start of every session and after finishing tasks, surfacing relevant ones at the right time and detecting when ideas have been completed.

## How It Works

**Capture an idea mid-task:**
```
/ideas build a notifications system
```
Claude saves it with context (what you were working on, why it might matter) and keeps going. Takes about 2 seconds.

**View your ideas:**
```
/ideas
```
Shows all open ideas with their context and timestamps.

**Mark one done manually:**
```
/ideas done 3
```

**Auto-completion:** Claude also detects when you've built something that matches an open idea and marks it done for you.

## What Gets Saved

Each idea is stored in `.claude/ideas.md` in your project directory:

```markdown
### Idea #1
- **Status:** open
- **Added:** 2026-03-27
- **Idea:** Build a client portal with login and project status tracking
- **Context:** Was working on the landing page and realized clients have no way to check progress
- **Why it matters:** Reduces back-and-forth emails and makes the business feel more professional
```

See [`example-ideas.md`](example-ideas.md) for a full example of what a project's ideas file looks like.

## The "Always Come Back" Feature

This is what makes `/ideas` different from a todo list. By adding a snippet to your project's `CLAUDE.md`, Claude is instructed to:

- **At session start:** Read your ideas silently. If any are relevant to the current task, mention them. If you don't have a task yet, suggest picking one up.
- **After completing work:** Check if any open ideas relate to what was just built. Suggest the next one. Detect if any were just completed.

This means ideas never get lost. Claude keeps them in mind and brings them up when the timing is right.

## Installation

### 1. Install the `/ideas` slash command

Copy the skill folder to your Claude Code skills directory:

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills/ideas

# Copy the skill file
cp skills/ideas/SKILL.md ~/.claude/skills/ideas/SKILL.md
```

This makes `/ideas` available in **all your projects**.

### 2. Add the CLAUDE.md snippet to your project

Copy the contents of [`claude-md-snippet.md`](claude-md-snippet.md) and paste it into your project's `CLAUDE.md` file (create one if it doesn't exist).

This is what tells Claude to proactively check and surface ideas. **You need to do this per project** — ideas are scoped to each project, and so are the instructions.

That's it. Start your next Claude Code session and try `/ideas something cool I want to build later`.

## File Structure

```
claude-ideas/
├── README.md                 # You're reading it
├── skills/
│   └── ideas/
│       └── SKILL.md          # The /ideas slash command (copy to ~/.claude/skills/ideas/)
├── claude-md-snippet.md      # Paste this into your project's CLAUDE.md
└── example-ideas.md          # Example of what a project's .claude/ideas.md looks like
```

## How Ideas Are Stored

- Ideas live in `.claude/ideas.md` **inside each project** — they're project-specific
- The `/ideas` skill is **global** — installed once, works everywhere
- The `CLAUDE.md` snippet is **per-project** — add it to each project where you want the "come back to ideas" behavior

## FAQ

**Does this work with any Claude Code project?**
Yes. The skill is global and the ideas file is just markdown. Works with any language, framework, or project type.

**Can I edit the ideas file manually?**
Absolutely. It's just a markdown file. Edit it however you want.

**What if I don't add the CLAUDE.md snippet?**
`/ideas` still works for capturing and listing. You just won't get the automatic "come back to ideas" behavior at session start and after tasks.

**Does Claude actually detect when ideas are done?**
Yes. If Claude notices during normal work that a feature matching an open idea has been built, it marks it complete. It's not perfect — sometimes you'll want to manually mark things done — but it catches the obvious ones.

**Can I use this with other AI coding tools?**
The skill format is specific to Claude Code, but the ideas file (`.claude/ideas.md`) is just markdown. You could adapt the concept for other tools.

---

Built by [@ethanplusai](https://github.com/ethanplusai)
