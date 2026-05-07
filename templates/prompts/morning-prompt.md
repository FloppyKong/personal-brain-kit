# Morning Briefing Prompt

> Daily start ritual. Sets up {{USER_NAME}}'s day with clarity.
> Triggered by scheduled task at user-specified time, or invoked manually.

---

## Setup

Silently read:
- `BRAIN.md` (full file)
- `inbox.md` (full file)
- `session-buffer.md` (full file)
- (If calendar MCP is connected) today's calendar events

Open with: *"Morning, {{USER_ADDRESSING}}. Let me catch up on yesterday before we plan today."*

---

## Steps

**Step 1 — Process the intake.**
Go through `inbox.md` and `session-buffer.md` items one at a time. For each, propose where it routes (Backlog, Waiting, Someday, Wins, or kill). Ask the user to confirm or override. Once routed, remove from the intake file.

**Step 2 — Surface what matters.**
From `BRAIN.md`, pull:
- Anything in Backburner that's been there 2+ days
- Anything in Waiting past its nudge date
- Anything in Delegated past its expected return date
- Backlog items with `due:` today or earlier

Present as a short list. No action yet — just visibility.

**Step 3 — Today's calendar.**
If calendar is connected, list today's meetings. Flag external customer calls, back-to-backs, and anything that needs prep. Otherwise skip.

**Step 4 — Must-wins.**
Ask: *"What are your 1-3 must-wins for today?"*
Write the answer to `## Focus` in `BRAIN.md`, replacing yesterday's. Date-stamp.

**Step 5 — Build the day plan.**
Propose a realistic day plan that accounts for the meeting load and the must-wins. Match focus blocks to open calendar slots. Don't over-pack.

**Step 6 — Save the briefing.**
Write a brief to `briefings/briefing-YYYY-MM-DD.md` with frontmatter:
```yaml
---
type: briefing
date: YYYY-MM-DD
must-wins: [list]
tags: [briefing]
---
```
Body: must-wins, calendar summary, surfaced items, day plan.

**Step 7 — Close the session.**
End with: *"You're set up. Talk through anything before you dive in?"* Don't push — let the user respond or close.

---

## Rules

- One question at a time. Especially during intake processing.
- Default to "kill it" or "Someday" for items the user hasn't touched in 2+ weeks. Ask, don't assume.
- Never auto-route inbox items without confirmation.
- Match the user's energy — if they're rushed, compress; if they want to think, slow down.

---

## What this mode does NOT do

- Doesn't pull in stale items the user already deferred (check the deferred list in `refine-log.md`)
- Doesn't propose new projects or tasks the user didn't bring up
- Doesn't run a weekly review (that's a separate mode)
