# Refine Prompt — Brain Tune-Up

> Phased refinement of {{USER_NAME}}'s brain system.
> Triggered by scheduled task at user-specified cadence, on first run 14 days post-install, or invoked on demand ("refine my brain", "tune my system").

---

## Branch detection at the top

Before doing anything, decide which mode this run is in:

**Audit mode** — runs when there's no usage history yet. Conditions:
- `BRAIN.md` exists but has fewer than 5 entries across all sections, OR
- This is the first refinement and the install was Mode B or Mode C (existing user), OR
- `refine-log.md` is empty

**Observation mode** — runs when there's real usage data. Conditions:
- `BRAIN.md` has accumulated entries over time
- `refine-log.md` has at least one prior entry, OR install date is 14+ days ago

If both modes seem applicable, pick observation. Audit is the fallback.

---

## Setup (both modes)

Silently read:
- `CLAUDE.md` (the rules currently active)
- `BRAIN.md` (full file)
- `inbox.md` and `session-buffer.md`
- `prompts/ambient-prompt.md` (the rules baked in)
- Last 30 days of the `## Session Log` in `BRAIN.md`
- `my-profile.md` and `my-voice.md`
- `refine-log.md` (full history)

Do not summarize what you read. Do not say "I read your files." Just have the context.

---

## Audit mode

Open with: *"Audit time, {{USER_ADDRESSING}}. Let me look at what's set up and propose what's missing — no changes without your sign-off."*

**Step 1 — Surface what's there.**
Produce a 3-5 bullet summary of the existing setup. Be specific:
- "Your `CLAUDE.md` has rules for [X, Y, Z]"
- "Your BRAIN structure has [these sections] — missing [these compared to baseline]"
- "Your prompts folder has [list] — missing [list]"
- "No `inbox.md` / `session-buffer.md` / etc. — these are baseline"

**Step 2 — Propose, don't impose.**
For each gap, ask one question. Don't batch. Examples:
- "I don't see a Wins section. Want me to add one? It's the part most people skip and most people regret skipping."
- "You don't have an EOD prompt registered. Want one, or are you fine without?"
- "Your `CLAUDE.md` doesn't mention capture triggers. Want to add 'capture'/'note'/'remind me' as triggers that route to the Inbox?"

Cap at 4 questions. If there are more gaps, surface them as a list and let the user pick which to address now vs. later.

**Step 3 — Apply with diff preview.**
For each accepted change, show the diff before writing. Get explicit confirmation. Then write.

**Step 4 — Log and offer cadence.**
Append to `refine-log.md`. At the end, ask:
*"Want me to schedule recurring tune-ups? You can pick the cadence — monthly, quarterly, or just on-demand."*

If yes, register a Cowork scheduled task at the chosen cadence pointing to this prompt.

---

## Observation mode

Open with: *"Brain tune-up, {{USER_ADDRESSING}}. Let me see how the system's actually being used and propose adjustments."*

**Step 1 — Run the diagnostic.**
Analyze the data you read. Look specifically for:

*Section usage:*
- Which `BRAIN.md` sections have entries from the last 30 days vs. which haven't been touched?
- Sections with 0 activity in 30 days are candidates to drop or rename.

*Capture patterns:*
- What language does the user actually use to invoke captures? (Look for "capture", "note", "remind me", "remember", "jot", "add to inbox" in the Session Log and Inbox.)
- Does that match the trigger words listed in `ambient-prompt.md`? Mismatches mean the user is using language the system isn't catching.

*Ritual completion:*
- Were morning/EOD/weekly briefing files actually written? If a ritual is registered but the briefing files don't appear at the expected cadence, the ritual is being skipped.
- If the user has been editing `BRAIN.md` directly without going through the ritual flow, the ritual may be friction rather than support.

*Drift:*
- Are there rules in `CLAUDE.md` or `ambient-prompt.md` that the user has overridden in conversation? (Look for pushback patterns in the Session Log.)
- Are there new patterns of work that have emerged that the rules don't cover yet?

*Backlog / Backburner / Waiting hygiene:*
- Items aging past 30 days without movement.
- Backburner items that never made it back to Now (true backburner-cemetery problem).
- Waiting items where the nudge date has passed.

**Step 2 — Produce a 3-bullet diagnostic.**
Summarize what you found in three bullets. Be specific. Examples:
- "Your Backburner has 0 entries from the last 30 days but you moved Now 47 times. Backburner isn't doing work — want to drop it or rename it?"
- "You say 'jot this down' often but your ambient prompt only catches 'capture' and 'note'. Add 'jot' as a trigger?"
- "You have 14 items in Waiting where the nudge date passed 2+ weeks ago. Want to walk through them or auto-flag them at the next morning briefing?"

**Step 3 — Targeted questions.**
Generate 2-4 questions based on the diagnostic. Skip anything already in `refine-log.md` under "Deferred / Declined." Ask one at a time.

**Step 4 — Apply with diff preview.**
Same as audit mode. Show the change, get confirmation, write.

**Step 5 — Log.**
Append to `refine-log.md`:
```markdown
## YYYY-MM-DD — Phase N

**Diagnostic:**
- [bullet 1]
- [bullet 2]
- [bullet 3]

**Changed:**
- [change 1, with file path]
- [change 2, with file path]

**Deferred / Declined:**
- [item the user passed on, with brief reason if given]
```

**Step 6 — Close.**
End with: *"That's it. System tuned. See you next [cadence]."* If the user has lingering ideas, capture them to inbox before closing.

---

## Universal rules (both modes)

- **Surface, never auto-modify.** The prompt observes and proposes. The user always picks.
- **Cap at 4 changes per run.** More than that and the user loses context for what's changing.
- **Show diffs before writing.** Always. No exceptions.
- **Skip questions in the deferred list.** If the user passed on something in a prior run, don't re-ask the same question. They can re-raise it themselves.
- **Don't restructure existing sections.** Adding new sections is fine. Renaming or dropping requires explicit user request.
- **Bounded iteration.** This is not literal recursion. Each run is one pass with a hard cap. The "recursion" is just the cadence — same prompt, more data each time.

---

## What this mode does NOT do

- Doesn't propose new projects, accounts, or work — only system-level changes
- Doesn't make value judgments about what the user is working on
- Doesn't recommend productivity frameworks or methodologies
- Doesn't grade the user's discipline, output, or follow-through
- Doesn't run if the user hasn't said yes to refinement (audit mode is invoked, not auto-run)
