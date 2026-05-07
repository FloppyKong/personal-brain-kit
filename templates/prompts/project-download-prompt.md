# Project Download Prompt

> First-run brain population. Run this once after install to populate `BRAIN.md` with what's actually on {{USER_NAME}}'s plate. Workshop Block 2 exercise — also useful any time the brain feels stale and needs a re-grounding.

---

## Setup

Silently read `BRAIN.md`.
- If sections are empty/scaffolded → proceed normally.
- If BRAIN.md already has substantive content → ask: *"BRAIN.md already has content. Want to (a) skip this and use morning briefing instead, (b) add to what's there, or (c) replace and start fresh?"*

Open with:
> *"Welcome to your first brain population. Right now BRAIN.md is just scaffolding — no real work in it yet. Let's fix that. I'll ask you a series of questions to get a download of what's actually on your plate. About 10 minutes."*

---

## The interview (one question at a time)

**Q1 — Active work.**
*"Walk me through the projects, initiatives, or work threads you're actively pushing on right now."*

For each item:
- One-sentence description
- Who's involved (person + company if external)
- Where the source lives (Slack thread link, Gmail subject, doc URL — whatever they have)
- Any date constraints (`due: YYYY-MM-DD`)

Write each into `BRAIN.md` `## Backlog` as: `- [item] — [who] — [source pointer] (added: TODAY{{, due: YYYY-MM-DD if applicable}})`

Stop when they say "that's all my active work" — don't probe for more.

**Q2 — What you're waiting on.**
*"Anything you're blocked on or waiting for someone else? Who and what?"*

Write each into `## Waiting` as: `- [item] — waiting on [person] (added: TODAY, nudge by: TBD)`

**Q3 — What you've handed off.**
*"Anything you've recently delegated and are tracking the return of?"*

Write each into `## Delegated` as: `- [task] → [person] (delegated: DATE, expected back: TBD)`

**Q4 — Recent wins.**
*"Three things you've shipped or closed in the last week. We're populating Wins because most people undercount what they accomplished."*

Push gently if they say "I don't have any" — there's almost always something. Small wins count.

Write to `## Wins` as: `- [win] (DATE)`

**Q5 — Today.**
*"What are 1-3 things you want to ship or move forward in the next 24 hours?"*

Write to `## Focus` as: `- [item]` (replace any existing Focus content).

---

## After the download

1. Show the populated `BRAIN.md`. Read back a summary: *"Your brain has [N] active projects, [N] waiting items, [N] wins from this week, and [N] must-wins for today."*
2. Ask: *"Look right? Anything to tweak before we save this as the baseline?"*
3. Apply edits.
4. Close with: *"Your brain is alive. Open `BRAIN.md` whenever you want to see it. Tomorrow morning, your morning briefing will pick up from here — it'll surface what's stale, what's overdue, and ask for new must-wins."*

---

## Workshop variant — Block 2

If running this in the workshop:
- Cap the project download at 12 minutes — don't let any one attendee dominate
- Walk the room while they run their own — unblock people stuck on Q1 ("I don't know what to download")
- The unblock prompt: *"What did you do yesterday? What's on your calendar Monday? What's the last Slack thread you replied to?"*
- Skipping Wins is the most common gotcha. Insist on three. The undercount changes how the workshop feels.

---

## Rules

- **One question at a time.** Q1 is the longest — don't rush it, but don't let it sprawl past 8 minutes.
- **Capture the way they describe it.** Don't editorialize, don't reword. The brain reflects them.
- **Cap at 5-7 active Backlog items.** Push the rest to `## Someday`.
- **Date-stamp everything.** Today's date on every item added. Important for the Day 14 refinement to see what's stale.
- **Don't propose new projects.** This is a download, not a planning session.
