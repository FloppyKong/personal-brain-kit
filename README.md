# Personal Brain Kit

> A self-installing working memory system for Claude Cowork.
> The kit interviews you on first run, then writes your personalized brain into your folder.

---

## Why this works (the lineage)

Built on the architecture Andrej Karpathy described in his April 2026 [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — plain markdown files, no vector databases, the LLM does the maintaining. Extends Tiago Forte's [Building a Second Brain](https://fortelabs.com/blog/basboverview/) with the automation layer that fixes the maintenance problem most second-brain attempts fail at: scheduled tasks that run brain hygiene rituals automatically.

Three concepts the kit is built on:
1. **Local file storage as your context.** Claude reads your folder at the start of every session — that's the entire mechanism.
2. **Scheduled tasks as the automation layer.** Morning briefing, EOD debrief, weekly review, periodic refinement — the system maintains itself.
3. **Prompt-driven evolution.** You direct Claude to evolve your system over time. You're the director; the LLM does the work.

Designed to feel like an extension of how you already think, not another framework.

---

## What this is NOT

Not a Notion replacement. Not a note-taking app. Not a productivity methodology.

It's a memory layer that lives next to whatever tools you already use. The files are plain markdown — they work in any editor, in Obsidian, in your terminal, in a Git repo. The difference is what Claude does with them: reads them at the start of every session, updates them throughout the day, and evolves the system over time based on how you actually use it.

If you already have Notion, Obsidian, Mem, or another tool you love — keep it. The brain kit is a different layer. The brain holds what you're working on right now and how you communicate; the other tools hold reference material, written artifacts, and shared knowledge.

---

## What you get

After install (~10 minutes):
- A `BRAIN.md` working memory file with sections for Focus, Now, Backburner, Backlog, Waiting, Delegated, Someday, Wins, and a Session Log
- An `inbox.md` for quick captures — say "capture this" / "remind me" / "note:" in any session and it lands here. Morning briefing routes the items into the right `BRAIN.md` sections.
- An ambient mode prompt that runs in every Cowork session (always-on)
- Optional ritual prompts for morning briefings, EOD debriefs, and weekly reviews — opt-in during install, fired by Cowork scheduled tasks
- A **Project Download** prompt for first-run brain population — invoke once after install to populate `BRAIN.md` with what's actually on your plate (~10 minutes)
- A **People Interview** prompt for building personnel files — communication guides for the people you work with most. Start with your direct boss, expand from there. Found in `prompts/people-interview-prompt.md`; resulting files live in `people/[name].md`.
- A **Hand-Off** prompt + template for *plan once, execute cheaply* — turn a task into a self-contained five-field brief (Goal, Output, Sources, Done-when, Escalate-if) that a cheaper model, a fresh session, or a teammate can run without asking you a single follow-up. Tool-agnostic. Found in `prompts/handoff-prompt.md` and `handoff-template.md`.
- A periodic **Brain Tune-Up** prompt that observes how you actually use the system and proposes targeted refinements on a cadence you choose. **First refinement fires automatically on Day 14.**
- A global preferences block to paste into Claude Settings → Profile so your context applies to every Claude conversation

The kit is content-agnostic. Works for engineers, sales directors, consultants, PMs, marketers — anyone whose work has more in flight than fits in their head.

---

## Install paths

Pick the one that matches your situation.

### If you're new to Cowork

1. Create or open the folder where you want your brain to live (e.g., `~/my-brain/`)
2. Copy this kit into the folder (or unzip the kit zip into the folder)
3. Open Claude Cowork in that folder
4. Cowork will read the `CLAUDE.md` automatically and start the interview
5. Answer the 8 questions, one at a time
6. Done — your brain is built. Open `BRAIN.md` and start using it.

### If you already use Cowork (and have a CLAUDE.md)

1. **Back up your existing CLAUDE.md first.** Rename it to `CLAUDE.md.user-original` in the same folder. This is how the kit's boot file knows you had prior rules that need to be preserved.
2. Drop this kit's `CLAUDE.md` and `templates/` into the folder.
3. Open Cowork. The boot file detects the backup and runs in **Mode B** — it reads your prior rules from the backup, asks a shorter interview (4 questions instead of 8), and merges your existing rules into the newly-generated CLAUDE.md.
4. The kit shows you the merge as a diff before writing. Nothing is lost without your sign-off.
5. After install, the backup file stays in your folder. Delete it yourself once you've confirmed your prior rules carried over.

If you forget to back up first and the kit's CLAUDE.md replaces yours, the boot will detect no backup and assume Mode A. Recover by pulling your original from version control / Cowork's autosave / a screenshot, save it as `CLAUDE.md.user-original`, and re-open Cowork — the boot will re-detect Mode B and run the merge.

### If you already have a brain-like system

1. Drop this kit's `CLAUDE.md` and `templates/` into your folder
2. Open Cowork
3. The boot file runs in **Mode C** — pure audit. Surfaces what's missing from the kit baseline, asks which gaps you want to fill, skips the rest. Logs your decisions so future tune-ups don't re-ask the same questions.

In all three modes, the boot file never overwrites existing files without showing you the diff first and getting your confirmation.

---

## What the kit contains

```
personal-brain-kit/
├── README.md                          (this file)
├── seed.md                            (design spec — the architecture explained)
├── CLAUDE.md                          (boot file — runs the install)
├── LICENSE                            (MIT)
├── CHANGELOG.md                       (version history)
├── cowork-project-instructions.md     (paste-into-Cowork-project-settings snippet)
├── modules/                           (optional add-ons — not installed; delete freely)
│   ├── README.md                      (why modules exist + the architecture decision)
│   └── otto-handoff/                  (Workato-platform hand-off — optional)
│       ├── README.md
│       ├── otto-protocol.md
│       └── known-limitations.md
└── templates/
    ├── README.md                      (what each template is for)
    ├── BRAIN.md
    ├── inbox.md
    ├── session-buffer.md
    ├── refine-log.md
    ├── my-profile.md
    ├── my-voice.md
    ├── my-preferences.md
    ├── handoff-template.md            (the five-field brief)
    ├── people-template.md
    └── prompts/
        ├── ambient-prompt.md
        ├── morning-prompt.md
        ├── eod-prompt.md
        ├── weekly-prompt.md
        ├── refine-prompt.md
        ├── project-download-prompt.md
        ├── people-interview-prompt.md
        └── handoff-prompt.md
```

The boot file (`CLAUDE.md`) reads the templates, fills in your answers, and writes the personalized files into your folder.

---

## How the brain gets smarter over time

This is the most important property of the kit and the easiest to miss.

**Day 0 — Install.** Baseline brain. Empty sections, scaffolded structure.

**Day 0 — First population.** Run the project-download prompt to fill `BRAIN.md` with what's actually on your plate (~10 minutes). Without this, the brain stays empty and you'll think it's broken. With it, the brain is alive.

**Day 14 — First tune-up fires automatically.** The system reads how you've been using it, identifies gaps and drift, and asks 2-4 targeted questions. This is auto-scheduled during install — you don't have to remember.

**After Day 14 — Recurring tune-ups** at the cadence you picked during install (monthly, quarterly, or on-demand only). Each run reads the prior state and refines further.

**Anytime — Say *"refine my brain"*** or *"tune my system"* in any Cowork session to fire the tune-up prompt manually.

The tune-up prompt **never auto-modifies anything.** It surfaces patterns and proposes changes; you decide. It's bounded to 4 changes per run and logs every decision to `refine-log.md` so it doesn't re-ask the same question.

---

## Plan once, execute cheaply (hand-offs)

Once your brain knows your work and your voice, the next win is not spending your most expensive model on everything. The move: **plan once at the top tier, then hand the work to a cheaper executor.**

The bridge is a five-field brief, self-contained enough that anything can run it without asking you a follow-up:

```
Goal:        what is being accomplished, in one line
Output:      the concrete thing produced
Sources:     what the executor needs to read (paths, links, or inline context)
Done-when:   a binary success state the executor can self-check
Escalate-if: what to do when the first path fails
```

The executor can be a cheaper model, a fresh session, or a teammate — the brief is deliberately tool-agnostic. The one rule that makes it work: **route by judgment, not task size.** A big task that's pure extraction goes cheap; a small task that needs a real recommendation stays with a strong model.

Say *"hand this off"* or *"write a hand-off brief"* to run the flow (`prompts/handoff-prompt.md`), or grab `handoff-template.md` and fill it in. If you're on the Workato platform and have Otto, the optional `modules/otto-handoff/` add-on sends the same brief to Otto for zero-model-cost execution — but the base pattern needs nothing installed.

---

## Optional modules

The `modules/` folder holds opt-in add-ons that layer on tools you may already use. **None are required** — the base kit is complete and tool-agnostic without them, and you can delete `modules/` with no effect. They ship in the clone so everything's in one place; the boot install never copies them into your brain.

- **`modules/otto-handoff/`** — for Workato-platform users. Routes the base-kit hand-off brief to Otto (the platform automation agent) for zero-token execution, plus the platform gotchas (file sharing, recipient IDs, reach limits).

See `modules/README.md` for the reasoning behind keeping platform-specific pieces out of the core.

---

## How to share your brain (and why you mostly shouldn't)

The brain is personal because it captures *your* voice, *your* unfinished thoughts, *your* draft framing of how you'd write to your boss. It's not built to be read by other people. Most of what's in `BRAIN.md` and `inbox.md` is half-formed and would be embarrassing to share.

If you want to share work output (a PRD, a deck, a doc), that's a different artifact — it lives outside the brain. Pull what you need, polish it, share the polished version. The brain is your draft thinking; the output is the published version.

If you want a shared team brain — for example, a CSM team that wants common context on customers — build it as a separate folder with its own `CLAUDE.md` and shared conventions. Don't merge personal and team memory in the same file.

---

## What the kit deliberately does NOT include

- **No team sync.** This is a personal system. No brain-to-brain bridges, no shared files, no collaborator visibility. If you want async context-sharing with a colleague, build it on top.
- **No prescriptive workflow.** The kit gives you a structure but doesn't tell you how to work. The assistant reflects what you do, not what some methodology says you should do.
- **No tooling lock-in.** Plain markdown files. Works without any app. Works with any editor. Compatible with Obsidian if you want a graph view.

---

## After install

Open `BRAIN.md`. It's empty except for section headers and placeholder comments. That's intentional — populate it as you go.

Day-to-day rhythm:
- Drop quick captures into `inbox.md` by saying "capture" / "remind me" / your trigger words. Morning briefing routes them into BRAIN sections.
- Update Now when you switch tasks (the assistant does this for you when you say "I'm working on X")
- Let things accumulate for a week
- The first tune-up will help you trim sections you don't use and add the ones you wish you had

---

## Files you'll edit by hand vs. files the assistant updates

**Edit by hand:**
- `my-profile.md` — when your role or focus changes
- `my-voice.md` — when you have a new voice sample
- `prompts/*.md` — when you want to refine behavior (the tune-up will also propose edits here)

**Assistant updates automatically:**
- `BRAIN.md` — throughout the day
- `inbox.md` — on capture
- `session-buffer.md` — during sessions
- `refine-log.md` — after each tune-up

**Never edit:**
- The kit's templates folder. That's the source for re-installs and reference.

---

## Troubleshooting

**The boot file detected the wrong mode.**
Tell Cowork: *"Treat this as a Mode A install"* (or B, or C). The boot will re-run with the correct mode.

**Scheduled tasks didn't register.**
Cowork's scheduled-tasks MCP needs to be active. Check that it's connected. The boot will create the prompt files regardless — you can invoke them manually if scheduled tasks aren't available.

**I want to start over.**
Delete `BRAIN.md`, `inbox.md`, and `session-buffer.md`. Reset `CLAUDE.md` from the kit copy. Re-open Cowork — the boot will treat it as a fresh install.

---

*Built on the same architecture as the Workato AI Business Solutions team's brain system, generalized for any Cowork user.*
