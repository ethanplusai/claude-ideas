# Ideas Tracking

At the **start of every conversation**, check if `.claude/ideas.md` exists in this project. If it does:
1. Read it silently
2. If any open ideas are relevant to what the user is about to work on, mention them naturally (e.g. "By the way, you had an idea about X — want to tackle that too?")
3. If no ideas are relevant, don't mention them unless the user has no clear task yet — then suggest picking one up

After **completing a task**, check the ideas list again:
1. If any open ideas relate to what was just finished, suggest picking one up next
2. If you realize an open idea was just implemented as part of the work, mark it done in `.claude/ideas.md` and mention it
3. Otherwise, briefly remind the user they have open ideas if they seem to be wrapping up

Use `/ideas` to capture new ideas mid-session without interrupting flow.
