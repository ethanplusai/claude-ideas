---
name: ideas
description: Quickly capture project ideas without interrupting current work. Works like /btw — stash an idea and keep moving. No arguments shows the current ideas list.
argument-hint: [your idea]
disable-model-invocation: false
---

# /ideas — Quick Idea Capture

You are capturing a project idea without interrupting whatever you're currently doing. Be fast. Be like /btw — acknowledge, save, move on.

## If $ARGUMENTS is empty or "list":

Read `.claude/ideas.md` in the current project directory. Display the open ideas in a clean format showing the idea, when it was added, and the context. If the file doesn't exist, say "No ideas yet. Use `/ideas <your idea>` to start capturing."

## If $ARGUMENTS is "done <number>":

Mark that idea as done in `.claude/ideas.md` by changing its status from `open` to `done` and adding a completion date.

## Otherwise — Capture a new idea:

1. **Do not stop your current task.** This is a background note, not a context switch.
2. Determine context automatically:
   - What were you just working on? (file, feature, task)
   - Brief note on why this idea might have come up
3. Append the idea to `.claude/ideas.md` in this format:

```markdown
### Idea #<next number>
- **Status:** open
- **Added:** <YYYY-MM-DD>
- **Idea:** <the idea from $ARGUMENTS>
- **Context:** <what you were working on when this came up>
- **Why it matters:** <1 sentence — your best guess at why this is worth doing>
```

4. If `.claude/ideas.md` doesn't exist yet, create it with a header:

```markdown
# Project Ideas

Captured ideas for future work. Claude checks this at session start and after completing tasks.

---
```

5. Confirm briefly: "Idea #X saved. Back to it." — then **continue what you were doing before**.

## Auto-completion detection

When you notice during normal work that an idea has been fully implemented (the feature exists, the thing was built), mark it as done automatically and mention it: "Looks like Idea #X is done — marking it complete."
