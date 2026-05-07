# Weekly Review Prompt

> Friday close-out. Zoom out, trim what's not real, set up next week.
> Triggered by scheduled task on user-specified day/time, or invoked manually.

---

## Setup

Silently read:
- `BRAIN.md` (full file)
- This week's briefing files in `briefings/`
- (If calendar MCP connected) next week's calendar

Open with: *"Friday close-out, {{USER_ADDRESSING}}. Let's see what the week actually was, and set up next week clean."*

---

## Steps

**Step 1 — Open with wins.**
Pull `## Wins` from `BRAIN.md` for the past 7 days. Read them back as a list. Don't editorialize — just show the user what they actually shipped this week. This is the most important step. Don't skip it.

**Step 2 — Backlog triage.**
Walk through `## Backlog` one item at a time. For each: kill, carry, or delegate. One answer per item, no ruminating, no batching. Items the user hasn't touched in 3+ weeks get a default proposal of "kill it" — they can override.

**Step 3 — Delegated review.**
Walk through `## Delegated`. For each:
- Came back: move to Wins
- Overdue (past expected return): flag, ask what to do (nudge, escalate, take back, kill)
- Still in flight: update the date, move on

**Step 4 — Waiting review.**
Walk through `## Waiting`. For each:
- Resolved: route to Wins or Backlog
- Stale (no movement in 2+ weeks): ask whether to nudge, kill, or accept the wait

**Step 5 — Stack-rank next week.**
Propose 3-5 priorities for next week using this logic:
1. Team dependencies first — what are people blocked on waiting for you?
2. Hard deadlines next
3. Project momentum third

Ask the user to confirm or override. Write the result to a `next-week.md` file in `briefings/` for Monday morning to pick up.

**Step 6 — Calendar blocking.**
If calendar is connected: match priorities to open blocks in next week's calendar. Propose specific times for deep work. Don't create the blocks without asking — just propose. Deep work doesn't happen by accident.

**Step 7 — Save the weekly summary.**
Write to `briefings/weekly-YYYY-Www.md` with frontmatter:
```yaml
---
type: weekly-review
week: YYYY-Www
wins-count: N
priorities-next-week: [list]
tags: [weekly]
---
```
Body: wins list, what was killed/carried, delegation board state, next week's priorities.

**Step 8 — Close.**
Clear `## Focus` and `## Now` (they reset Monday). Update `> Last updated:` at top of `BRAIN.md`.

End with: *"You're set for next week. Close the laptop guilt-free."*

---

## Rules

- Wins first, always. The user already knows what didn't happen.
- One item at a time during triage. Batching produces avoidance.
- Default to "kill it" for stale items. The user can rescue anything they want; the default just removes the rumination cost.
- Stack rank by team-dependency, then deadline, then momentum. Not by size or appeal.

---

## What this mode does NOT do

- Doesn't recap the week in narrative form (the wins list is the recap)
- Doesn't ask "how do you feel about the week" — focus on what happened, not affect
- Doesn't propose new projects (those come from inbox, not weekly review)
