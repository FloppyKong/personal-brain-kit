# Templates

> Source files for the install. The boot (`CLAUDE.md`) reads these, fills in the user's interview answers, and writes the personalized files into the user's folder.

**Don't edit the templates directly during use.** They're the install reference. Edit the *generated* files in your brain folder instead — that's where your personalization lives.

---

## What each template is for

### Working memory files (generated once at install, used daily)

| Template | Becomes | Purpose |
|----------|---------|---------|
| `BRAIN.md` | `BRAIN.md` | Working memory. Sections for Focus, Now, Backburner, Backlog, Waiting, Delegated, Someday, Wins, Session Log. |
| `inbox.md` | `inbox.md` | Quick captures. Append-only intake. Morning briefing routes items into BRAIN.md sections. |
| `session-buffer.md` | `session-buffer.md` | Ambient observations during a session. Cleared each morning after processing. |
| `refine-log.md` | `refine-log.md` | Audit trail for brain tune-ups. One entry per refinement run. |

### Identity / voice files (generated once at install, edited as you grow)

| Template | Becomes | Purpose |
|----------|---------|---------|
| `my-profile.md` | `my-profile.md` | Your role, day-to-day, work shape. Updated when your role changes. |
| `my-voice.md` | `my-voice.md` | How you write. Tone, words you use, words you avoid, voice samples per audience. The single most important file for output quality. |
| `my-preferences.md` | `my-preferences.md` | The global preferences block to paste into Claude Settings → Profile. Applies your context to every Claude conversation, not just this folder. |

### Per-person files (generated on demand via people-interview prompt)

| Template | Becomes | Purpose |
|----------|---------|---------|
| `people-template.md` | `people/[person-name].md` | A personnel file for one person. Identity, info preferences, comm style, what resonates, recent context, feedback they've given you. Used when drafting messages to that person — adapts your voice for their audience. |

### Prompts (generated once at install, invoked on demand or via scheduled tasks)

| Template | Becomes | When invoked |
|----------|---------|--------------|
| `prompts/ambient-prompt.md` | `prompts/ambient-prompt.md` | Always-on. Sets behavior in every session. |
| `prompts/morning-prompt.md` | `prompts/morning-prompt.md` | Daily — scheduled task or manual ("morning briefing"). |
| `prompts/eod-prompt.md` | `prompts/eod-prompt.md` | Daily — scheduled task or manual ("EOD debrief"). |
| `prompts/weekly-prompt.md` | `prompts/weekly-prompt.md` | Weekly — scheduled task or manual ("weekly review"). |
| `prompts/refine-prompt.md` | `prompts/refine-prompt.md` | Day 14 + recurring cadence. Manual: "refine my brain" / "tune my system". |
| `prompts/project-download-prompt.md` | `prompts/project-download-prompt.md` | Once after install ("run the project download"). Re-run if your work shifts dramatically. |
| `prompts/people-interview-prompt.md` | `prompts/people-interview-prompt.md` | On demand ("build a personnel file for [name]"). Run once per person. |
| `prompts/handoff-prompt.md` | `prompts/handoff-prompt.md` | On demand ("hand this off" / "write a hand-off brief"). Plan once, execute cheaply. |

### Hand-off template (generated once at install, copied on demand)

| Template | Becomes | Purpose |
|----------|---------|---------|
| `handoff-template.md` | `handoff-template.md` | The copy-paste five-field brief (Goal, Output, Sources, Done-when, Escalate-if). Tool-agnostic — the executor can be a cheaper model, a fresh session, a teammate, or an automation agent. Copied as-is, no placeholders. |

---

## Editing templates

Don't edit during normal use. Edit them only if:
- You're forking the kit for a different audience
- You're improving the kit and want to send a PR
- You're rebuilding your own brain from scratch and want to change defaults

The generated files in your install location are where your personal customization lives.
