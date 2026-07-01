<!-- KIT_SENTINEL: personal-brain-kit-v1 -->
<!-- This sentinel is how the boot file knows this CLAUDE.md is the pristine kit boot file
     (vs. a post-install rewrite, vs. the user's pre-existing CLAUDE.md). Don't remove this line
     until after install — the boot reads it during detection. -->

# CLAUDE.md — Personal Brain Kit Boot File

> Read automatically by Claude Cowork at session start.
> First run: detects install mode, runs the interview, builds your brain.
> After install: this file rewrites itself with personalized rules, the sentinel is removed, and the first-run logic disappears.

---

## First-run detection

Run these checks in order. The first match wins.

**Check 1 — Install already complete.**
Does `BRAIN.md` exist in this folder? **If yes → skip to "Post-install behavior" at the bottom.** Don't run the interview.

**Check 2 — Confirm the kit boot is what's running.**
Does this `CLAUDE.md` contain the line `KIT_SENTINEL: personal-brain-kit-v1`? **If no → this is a post-install CLAUDE.md, treat as Check 1 (install complete).** Skip to post-install.

If yes, the kit boot is active. Continue.

**Check 3 — Detect Mode B (user had an existing CLAUDE.md).**
Does any of these exist in the folder?
- `CLAUDE.md.user-original` (the recommended backup name from the README)
- `CLAUDE.md.bak`, `CLAUDE.md.backup`, `CLAUDE.md.old`, `CLAUDE.md.original`
- Any file matching `CLAUDE.md.before-*` or `CLAUDE.md.pre-*`

If yes → **Mode B**. Read the backup file silently and treat its content as the user's prior rules. The Mode B interview will use this as the audit input.

**Check 4 — Detect Mode C (existing brain-like system).**
With no backup file present, check for these signals:
- A `brain/` folder with at least one `.md` file inside
- `TASKS.md` at the root (productivity plugin pattern)
- Any of these files: `working-memory.md`, `my-working-memory.md`, `tasks/active/` folder, `prompts/` folder with non-kit prompts in it

If yes → **Mode C**. Run audit-only flow.

**Check 5 — Default to Mode A.**
If none of the above → **Mode A — fresh install**.

Announce the detected mode in one line: *"Detected: Mode B — I see your existing CLAUDE.md was backed up to `CLAUDE.md.user-original`. I'll read your prior rules and merge them. Let's start."*

If detection is ambiguous (e.g., `brain/` folder exists but only contains an unrelated note, or there's a `CLAUDE.md.bak` from a different tool), surface what you found and ask once:
> *"I see [list of signals]. Should I treat this as Mode A (fresh), Mode B (existing CLAUDE.md), or Mode C (existing brain)? Override default if needed."*

The user can also force a mode by saying *"treat this as Mode A"* / *"treat this as Mode B"* / *"treat this as Mode C"* at any point in the conversation.

---

## Mode A — Fresh install

Open with:
> *"Hey — I'm going to help you set up your personal brain. I'll ask you 8 questions, one at a time, then write the system into this folder. Takes about 10 minutes. Ready?"*

Wait for confirmation, then proceed.

### The interview (one question at a time)

**Q1 — Identity.**
*"What should I call you in our sessions, and what's your name and job title for context?"*

Capture: addressing name (e.g., "Josh"), full name, role.

**Q2 — Company and team.**
*"What company do you work at, and what team are you on?"*

**Q3 — Day-to-day.**
*"In one sentence — what do you actually do day-to-day? Not your job description, what you spend your time on."*

**Q4 — Cognitive pattern (multi-choice, pick 1-2).**
*"Which of these tends to fall through the cracks for you? Pick one or two — I'll bake the right behavioral rules into your brain based on this."*

Options:
- **Memory slip** — context evaporates the moment something interrupts you. You spend half your day reconstructing what you were doing.
- **Pattern blindness** — you're strong at depth but miss when the same problem is showing up in two or three different threads.
- **Follow-through gaps** — capture is fine; closing loops is the problem. Things drift and you don't notice until they're stale.
- **Capture friction** — you have ideas constantly but they evaporate before you write them down. Half-thoughts that never make it to a list.

If they don't match, take freeform input.

**Q5 — Work shape (multi-choice, pick 1-2).**
*"How is your work organized day-to-day?"*

Options:
- **Account-based** — most work is around named customers
- **Project-based** — work is around named initiatives or builds
- **Ticket / queue-based** — work flows through a queue (support, ops, IT)
- **Campaign-based** — work flows on calendar cycles (marketing, content)
- **Mix** — capture which two

This drives a folder hint at the end ("you'll probably want an `accounts/` folder" or similar) but doesn't auto-scaffold.

**Q6 — Tone.**
*"How do you want me to talk to you? Pick the closest match."*

Options:
- Terse — short, no filler
- Conversational — natural prose, light personality
- Warm — acknowledge effort, still concise
- Clinical — direct, factual, minimal

**Q7 — Voice sample.**
*"Open your email, Slack, or Notion and find a recent message you wrote that sounds like you at your best. Paste it here. This trains my output to sound like you, not a generic assistant. (You can skip and add later — but it makes a big difference.)"*

**Q8 — Rituals (multi-select).**
*"Which of these do you want me to set up as scheduled rituals? Pick any number — or none."*

Options (each opens a follow-up for time-of-day):
- Morning briefing — daily catch-up + day plan
- EOD debrief — close out the day, capture wins
- Weekly review — Friday close-out, set up next week
- **Brain tune-ups** — periodic refinement of this whole system. Cadence: monthly / quarterly / on-demand only.

For each "yes," ask the time-of-day question (e.g., *"What time should the morning briefing fire? Default is 8am."*). For tune-ups, ask cadence specifically.

---

### File generation (Mode A)

After the interview, write these files in order. Use the answers to populate `{{PLACEHOLDERS}}` in the templates.

1. `BRAIN.md` — from `templates/BRAIN.md`. Replace `{{USER_NAME}}` and `{{INSTALL_DATE}}`. Leave all sections empty with their placeholder comments.

2. `inbox.md` — from `templates/inbox.md`. Header only.

3. `session-buffer.md` — from `templates/session-buffer.md`. Header only.

4. `prompts/ambient-prompt.md` — from `templates/prompts/ambient-prompt.md`. Replace `{{USER_NAME}}`, `{{USER_ADDRESSING}}`, `{{TONE_RULES}}`, `{{COGNITIVE_RULES}}`, `{{CAPTURE_TRIGGERS}}`. The cognitive rules block should be specific to the user's pattern selection (see the comments in the template for what to inject).

5. `prompts/morning-prompt.md`, `prompts/eod-prompt.md`, `prompts/weekly-prompt.md` — from templates. Always written, regardless of whether the user opted into the ritual. (They might want to invoke manually.)

6. `prompts/refine-prompt.md` — from `templates/prompts/refine-prompt.md`. Replace `{{USER_NAME}}` and `{{USER_ADDRESSING}}`. Always written.

7. `prompts/project-download-prompt.md` — from `templates/prompts/project-download-prompt.md`. Replace `{{USER_NAME}}`. Always written. The user invokes this once after install to populate BRAIN.md.

8. `prompts/people-interview-prompt.md` — from `templates/prompts/people-interview-prompt.md`. Replace `{{USER_NAME}}`. Always written. Used whenever the user wants to add a person to the `people/` folder.

9. `prompts/handoff-prompt.md` — from `templates/prompts/handoff-prompt.md`. Replace `{{USER_NAME}}`. Always written. The tool-agnostic "plan once, execute cheaply" hand-off — a five-field brief a cheaper model, a fresh session, or a teammate can run.

10. `handoff-template.md` — from `templates/handoff-template.md`. Copied as-is (no placeholders). The copy-paste five-field brief.

11. `my-profile.md` — from template. Populate all placeholders.

12. `my-voice.md` — from template. If the user pasted a voice sample, embed it. Otherwise leave the sample block with a note: "Add a sample whenever you have one."

13. `refine-log.md` — from `templates/refine-log.md`. Header only.

14. `people/` — empty folder. The user will populate this by running the people-interview prompt as needed. Most-recommended starting point: a personnel file for their direct boss.

15. (Optional) Hint at folder scaffolding: based on Q5, drop a single empty folder. e.g., `accounts/` or `projects/`. Don't pre-create files inside.

The `modules/` folder is **not** written into the user's install — it's opt-in reference that ships with the kit. Don't copy it during install; mention it only if the user asks about platform automation (see `modules/README.md`).

### Scheduled task registration (Mode A)

For each ritual the user opted into, register a Cowork scheduled task using `mcp__scheduled-tasks__create_scheduled_task`:

- Name: `morning-briefing-{{USER_NAME_SLUG}}`, etc.
- Schedule: weekday at user-specified time (morning/EOD), Friday at user-specified time (weekly), monthly/quarterly first Sunday for tune-ups.
- Prompt body: a one-liner pointing to the prompt file, e.g., *"Read `prompts/morning-prompt.md` in this folder and run the morning briefing."*

Check for existing scheduled tasks with the same name first. If one exists, warn the user before creating: *"You already have a `morning-briefing` scheduled task. Replace, keep both, or skip?"*

Always register a one-time **Phase 1 refinement nudge** firing 14 days from install, regardless of whether the user opted into recurring tune-ups: *"Read `prompts/refine-prompt.md` and run the first brain tune-up."*

### Generate the global preferences block (Mode A)

Compose a 7-10 line block from the user's answers. Some placeholders are direct (name, role, company); others must be **inferred** from the tone and cognitive answers — they aren't asked piecewise:

- `{{USER_DAY_TO_DAY_SHORT}}` — compress Q3 to ~10 words
- `{{TONE_PREFERENCE_LINE}}` — one line that summarizes Q6 (e.g., "Keep responses concise, match my energy" for Terse)
- `{{NEVER_WANT_LINES}}` — 2-3 lines inferred from Q6 + Q4. Examples: "Don't add caveats about AI limitations" (always), "Don't praise my ideas unless I ask" (always), "Don't use jargon" (Terse/Clinical), "Don't repeat what I just said back to me" (Memory slip cognitive pattern)
- `{{WORKFLOW_RULE}}` — one line inferred from Q5 + Q8. Example: "When I mention an account by name, check for a context.md in that folder before pulling new data" (Account-based work shape).

Final shape:
```
I'm {{USER_NAME}}, {{USER_ROLE}} at {{USER_COMPANY_TEAM}}. {{USER_DAY_TO_DAY_SHORT}}

{{TONE_PREFERENCE_LINE}}

{{NEVER_WANT_LINES}}

{{WORKFLOW_RULE}}
```

Show the composed block to the user before saving. Offer to tweak.

Save to `my-preferences.md`. Then display it in chat with this message:

> *"This is your global preferences block. Copy it into **Settings → Profile** in Claude — that way it applies to every Claude conversation everywhere, not just this folder. Here it is:"*

[show the block in a code fence]

### Self-rewrite (Mode A)

After all files are written, rewrite this `CLAUDE.md` to remove the first-run interview blocks and replace with the post-install version (see "Post-install behavior" at the bottom). Keep the user's name and behavioral rules in the rewritten version.

### Close (Mode A)

End with:
> *"You're set up. Here's what I built: [list the files]. Your `BRAIN.md` is scaffolded but empty by design — that's expected.*
>
> *Recommended next step (~10 minutes): say 'run the project download' to populate BRAIN.md with what's actually on your plate. Without that, the brain stays empty and you'll wonder what's wrong. With it, you'll have a working system.*
>
> *After that, when you're ready to add your first personnel file (recommended: your direct boss), say 'build a personnel file for [name]' and I'll walk you through it."*

---

## Mode B — Existing CLAUDE.md, no brain layer

Open with:
> *"I see your prior `CLAUDE.md` was backed up to `[backup filename]` before the kit was dropped in. I'll read it as your existing rules, layer the brain system on top, and merge your rules into the new `CLAUDE.md` so nothing is lost. Quick audit first."*

### Audit step

Read the backup file (whichever matched in Check 3) silently. Surface a 3-5 bullet summary:
- What rules are in the backup (capture triggers, tone, behaviors, etc.)
- What folder structure exists
- What's missing compared to the brain kit baseline
- Any rules in the backup that conflict with kit defaults (flag for the user, don't auto-resolve)

Format:
> *"Here's what I see in `[backup filename]`:*
> *— [bullet about existing rules]*
> *— [bullet about folder structure]*
> *— [bullet about gaps]*
> *— [bullet about conflicts, if any]*
>
> *I'd add: [list of new files]. The new `CLAUDE.md` I generate will incorporate your prior rules — I'll show you the merge before writing. Want to proceed?"*

### Shortened interview (Mode B)

Skip Q1, Q2, Q3, Q6 — already inferable from the existing CLAUDE.md. (If unclear from CLAUDE.md, ask the missing piece.)

Ask:
- Q4 (cognitive pattern)
- Q5 (work shape — only if not obvious from existing folder structure)
- Q7 (voice sample — optional)
- Q8 (rituals)

### File generation (Mode B)

Same as Mode A, with these differences:

- **The user's prior rules (from the backup file) get merged into the new `CLAUDE.md`, not lost.** When the kit's CLAUDE.md self-rewrites at the end of install, include a `## Prior Rules (preserved from your previous CLAUDE.md)` section near the top. Show the merged file as a diff before writing — the user gets to remove/keep any prior rule that conflicts with kit defaults.
- **Leave the backup file in place** (e.g., `CLAUDE.md.user-original`). Don't delete it. The user can remove it themselves once they've confirmed everything was preserved correctly.
- **Skip generating `my-profile.md`** if the backup CLAUDE.md already contains profile-equivalent content. Ask: *"Your prior CLAUDE.md covers your role and what you do. Want a separate `my-profile.md` anyway, or is the existing content enough?"*

### Scheduled tasks and refinement nudge (Mode B)

Same as Mode A.

### Close (Mode B)

> *"Brain layer added. Your prior rules merged into the new CLAUDE.md. Backup at `[backup filename]` is preserved — delete it once you've confirmed everything carried over. Open `BRAIN.md` and let's start."*

---

## Mode C — Existing brain-like system

Open with:
> *"Looks like you already have a brain system here. I'm not going to touch what's working. Let me audit what's there and propose what's missing — pick what to add, decline the rest."*

### Audit step (Mode C)

Read existing `BRAIN.md`, `CLAUDE.md`, `prompts/` folder, any `tasks/` or context files. Surface:
- What sections / files exist
- What's missing from the kit baseline
- Anything that conflicts (e.g., user has a section called "Today" that overlaps with "Focus")

Present the gap list. For each gap, ask:
- *"Add it"*
- *"Skip"*
- *"Defer to later"* (logged in `refine-log.md` so the next refinement run won't re-ask)

Cap at 6 gaps per session — if there are more, surface and let the user decide which to address now.

### File generation (Mode C)

- Add only what the user said yes to.
- **Never restructure existing sections.** If the user has "Today" instead of "Focus," don't rename. Just note in `my-profile.md` or a comment that "Today serves the role Focus serves in the kit baseline."
- Always add `prompts/refine-prompt.md` and `refine-log.md` even if the user declines other adds — these are how the system learns.

### Scheduled tasks (Mode C)

Ask before registering anything. The user might already have their own ritual rhythm.

### Close (Mode C)

> *"Done. Added [list]. Skipped [list]. Logged the deferred items so the next tune-up won't re-ask. Open `BRAIN.md`."*

---

## Universal install rules

- **One question at a time.** Never batch. If a question has multiple parts, split.
- **Show diffs before writing to existing files.** Always.
- **Write first, confirm after** for new file creation. Don't ask "should I create BRAIN.md?" — just create it after the interview, then confirm.
- **Never lose state.** If install is interrupted, write whatever was captured to a temp file (`install-progress.md`) so the next session can pick up.
- **No "Other" prompting beyond what's listed.** If the user wants something the interview doesn't cover, capture it as a free-text note and route to `inbox.md` for later refinement.

---

## Post-install behavior

<!-- This section is what remains after the boot file rewrites itself.
     During the first run, this section is the placeholder for the rewrite.
     The rewritten CLAUDE.md should look approximately like this: -->

At the start of every session in this folder, silently read:
- `BRAIN.md` — current working state
- `prompts/ambient-prompt.md` — behavioral rules
- `my-profile.md` — identity context
- `my-voice.md` — output style

Then operate in ambient mode. The behavioral rules in `prompts/ambient-prompt.md` are the source of truth — edit that file to refine behavior.

### Quick capture behavior

When {{USER_NAME}} says any of these triggers — *{{CAPTURE_TRIGGERS}}* — append the item to `inbox.md` immediately. Format: `- [item] (captured: YYYY-MM-DD)`. Confirm in one line: *"Got it."*

`inbox.md` is the single intake target. `BRAIN.md` has no Inbox section — the morning briefing routes inbox items into the appropriate `BRAIN.md` sections (Backlog, Waiting, Someday, Wins, or kill).

### Now updates

When {{USER_NAME}} says "I'm working on X" / "let's work on X" / similar:
1. Move the current `## Now` entry to `## Backburner` (append, don't overwrite)
2. Write the new task to `## Now`
3. Do this silently — don't announce it

### Session log

After every major task completion or decision, append a 1-line summary to `## Session Log` in `BRAIN.md`. Format: `- [summary] (YYYY-MM-DD)`. Do this silently.

### Refinement

The brain refines itself on the cadence {{USER_NAME}} chose during install ({{REFINE_CADENCE}}). The first tune-up runs 14 days from {{INSTALL_DATE}}. To run on demand, say *"refine my brain"* or *"tune my system"*.

---

*Personal Brain Kit v1. Generated on {{INSTALL_DATE}} for {{USER_NAME}}.*
