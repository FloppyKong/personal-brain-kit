---
type: note
title: "Personal Brain Kit — Seed Document"
tags: [brain-system, seed, shareable, cowork]
date: 2026-04-28
status: ready
audience: shareable
---

# The Personal Brain Kit

> A self-installing working memory system for Claude Cowork. The seed is the design spec; the boot file (CLAUDE.md) interviews the user on first run, then writes the system into their folder.

---

## What this kit is

This is an external working memory layer for someone who works through Claude Cowork. It's not a productivity framework. It's not a to-do app. It's a persistent file-based brain that the assistant reads at the start of every session, writes to throughout the session, and uses to hold context across interruptions.

The core idea: you should not have to reconstruct what you were doing every time you open a session. The brain holds it. You just talk.

The kit installs in three modes depending on what's already in your folder. After install, it gets smarter over time through a phased refinement process — the system observes how you actually use it and proposes targeted improvements on a cadence you choose.

---

## Who this is for

Anyone using Claude Cowork who wants a personal second brain. The kit is designed to be content-agnostic — it works for an engineer tracking projects, a sales director tracking accounts, a consultant tracking clients, a PM tracking initiatives, or anyone whose work has more in flight than fits in their head.

The kit is **deliberately not** a team or shared system. It's personal. There's no inbound or outbound sync to other people's brains. If you want that, build it on top.

---

## The three concepts this kit teaches

The kit isn't just a folder full of files. It's a working demonstration of three concepts that, together, make a usable AI partner instead of a stateless tool.

**1. Local file storage as your context.**
Your folder *is* your context. Claude reads it at the start of every session — that's the entire mechanism. No vector databases, no RAG pipelines, no custom retrieval. Plain markdown files in a directory, and an LLM that's gotten smart enough to navigate them. This is the same pattern Andrej Karpathy used to produce ~400,000 words of structured knowledge in his LLM Wiki without writing any of it himself.

**2. Scheduled tasks as the automation layer.**
A passive memory is just a folder. Scheduled tasks turn it into a brain that initiates rituals — morning briefing, end-of-day debrief, weekly review, periodic refinement — automatically. This is what differentiates a personal *operating system* from a personal *encyclopedia*. Most second-brain attempts fail at maintenance; this layer is how the system maintains itself.

**3. Prompt-driven evolution.**
You stop thinking *"I need to organize my notes"* and start thinking *"Claude, evolve my system."* You're the director; the LLM does the work. The system gets smarter over time because you direct refinement passes — observed usage patterns, gaps, drift — and Claude proposes targeted changes you accept or reject. This is the mindshift that makes the whole pattern work.

These three concepts compound. The substrate enables the automation; the automation enables the evolution; the evolution makes the substrate sharper. Pulled apart, each is interesting. Together, they're a usable AI partner.

---

## The three install modes

When the boot file runs for the first time, it detects which state your folder is in and branches accordingly.

### Mode A — Fresh install
No `CLAUDE.md`, no `BRAIN.md`. Empty folder or near-empty.

→ Run the full 8-question interview. Build everything from scratch.

### Mode B — Existing CLAUDE.md, no brain layer
You already use Cowork. You have your own `CLAUDE.md` with your own rules, but no working memory file.

→ Read the existing `CLAUDE.md` silently. Surface a brief audit ("here's what I see in your setup"). Run a shortened interview (skip name/role/tone — already inferable). Generate the new files. **Append** a "Brain System" section to your existing `CLAUDE.md` rather than overwriting. Show a diff before writing.

### Mode C — Existing brain-like system
You already have a `BRAIN.md` or equivalent working memory structure.

→ Audit only. Surface what's there, propose what's missing from a minimal baseline, and ask whether to (a) merge what's missing, (b) show the diff and pick, or (c) leave it alone and just add the prompts/ folder. Never overwrite, never restructure.

The boot file should never modify an existing file without showing the proposed change and getting explicit confirmation.

---

## The core architecture

### `BRAIN.md` — your working memory

One file. Always open. Source of truth for everything in flight. Updated throughout the day.

```markdown
# Brain
> [Your name]'s working memory. Source of truth for everything in flight.
> Last updated: YYYY-MM-DD

---

## Focus
<!-- Today's 1-3 priorities. Set each morning, cleared each evening. -->

---

## Now
<!-- What you're actively working on right now. One item. -->

---

## Next
<!-- 1-2 things queued after Now. -->

---

## Backburner
<!-- Displaced from Now when something more urgent comes up. Triaged at EOD. -->

---

## Backlog
<!-- All in-flight tasks with context. -->

---

## Waiting
<!-- Blocked on someone else. Who and what. -->

---

## Delegated
<!-- Handed off. To whom and when. -->

---

## Someday
<!-- Good ideas, not now. -->

---

## Wins
<!-- Completed items with dates. Important — the brain forgets what it accomplished. -->

---

## Session Log
<!-- 1-line summary after each major task completion. Append, don't overwrite. -->
```

**Why this structure (not just "tasks"):**

- **Focus** is separate from **Now**. "Today's priorities" survives interruptions; "what I'm doing right this second" changes when you switch tasks.
- **Backburner** prevents Now items from vanishing when something new pushes them out. Triaged at EOD.
- **Waiting** and **Delegated** are different things. Waiting = you're blocked. Delegated = you handed off ownership.
- **Wins** matters more than it sounds. Most people undersell what they accomplished. Seeing it written down changes how you end your day.
- **Session Log** is the audit trail. One line per major task completion. Lets you reconstruct what happened on any given day.
- **Note: BRAIN.md has no Inbox section.** Captures live in `inbox.md` (see below) and get routed into the structured sections during the morning briefing. This avoids the duplication trap of having two places where captures could land.

### `inbox.md` — quick captures between sessions

Append-only. For things you consciously want to remember but haven't sorted yet. The assistant writes here immediately when you say "capture this" or "remind me." No asking first — write, then confirm.

### `session-buffer.md` — ambient session notes

A second intake file. Holds things that surface during a session but don't need immediate action: ambient observations, things to revisit, session learnings. Cleared each morning after processing.

The split between `inbox.md` and `session-buffer.md` keeps explicit captures (high-signal) separate from ambient residue (lower-signal). Without this split, the inbox becomes noise.

---

## The mode system

Each mode is a custom prompt that tells the assistant how to behave. The assistant reads `BRAIN.md` at session start and uses it as context.

### Ambient mode (always-on)
> Goal: Be there for whatever. No agenda.

Reads `BRAIN.md` silently, then opens with: *"Hey, I'm here. What's on your mind?"*

Behaviors:
- Quick captures go to `inbox.md` immediately. Write first, confirm after.
- Ambient notes go to `session-buffer.md`. No mention unless asked.
- "I'm working on X now" → silently moves old Now to Backburner, writes new Now.
- Never ends the session proactively.
- Never asks more than one question at a time.
- Matches your energy. Brief if you're brief.

### Morning briefing
> Goal: Start the day with a clear head. Don't start reactive.

Reads `BRAIN.md`, `inbox.md`, `session-buffer.md`, and (if available) your calendar. Surfaces what's overdue or stale. Asks for your 1-3 must-wins. Builds a day plan that accounts for your meetings.

### EOD debrief
> Goal: Close out cleanly. No open loops.

Asks what got done, what didn't, what came up — in that order. Triages the Backburner. Updates `BRAIN.md`. Acknowledges wins explicitly. Ends with one sentence: "You're good, everything's captured."

### Weekly review (Fridays or whenever your week closes)
> Goal: Zoom out. Trim what's not real.

Opens with wins. Triages the Backlog one item at a time (kill, carry, or delegate). Reviews the Delegated list. Stack-ranks next week. Blocks the calendar.

### Brain tune-up (refinement)
> Goal: The system gets smarter without you thinking about it.

Reads the system's own state, identifies gaps and drift, and proposes tailored changes. See the *Phased refinement model* section below.

The morning, EOD, weekly, and tune-up modes are all opt-in during install. Ambient is always active.

---

## Phased refinement model

A brain system that ships once and never changes will decay — the user's needs evolve, sections fall out of use, new patterns emerge. The kit handles this through a phased model.

### Phase 0 — Install
8 questions. Baseline brain. Captures enough to ship a usable system without overwhelming the user.

### Phase 1 — First refinement
Auto-scheduled to fire ~14 days after install. By now the system has real usage data. The refinement prompt observes:
- Which `BRAIN.md` sections have entries vs. which haven't been touched
- Capture trigger words actually used vs. configured
- Rituals registered vs. rituals actually completed
- Patterns in the Session Log

Then it produces a 3-bullet diagnostic and asks 2-4 *targeted* questions based on what it found. Never generic questions. After the run, it offers to register a recurring tune-up at the user's chosen cadence.

### Phase 2+ — Recurring tune-ups
Same prompt, more data each pass. User-specified cadence. Each run reads state produced by the prior run. Bounded iteration: max 4 changes per run, all user-gated, no auto-modification.

### On-demand
The user can say "refine my brain" / "tune my system" anytime to fire the same prompt outside the scheduled cadence.

### The introspection prompt — `prompts/refine-prompt.md`

The prompt branches at the top:

- **Audit mode** — runs when there's no usage history yet (Mode B/C users on first refinement). Reads the existing system, proposes what's missing from the baseline, never restructures.
- **Observation mode** — runs when there's usage history. Reads activity patterns, identifies drift, asks targeted questions.

Both modes follow the same rules:
- Surface patterns, never auto-modify
- Show diffs before any write
- Cap at 4 questions per run
- Log every run to `refine-log.md` (append-only) — date, diagnostic, what changed, what was deferred
- Skip questions already asked in prior runs

---

## Behavioral rules baked into every prompt

These are the rules that should appear in every mode's prompt.

**Never ask more than one question at a time.**
Multiple questions produce overwhelm. One question produces an answer.

**Write first, confirm after.**
When something needs to be captured, capture it immediately. Then say "Got it." Don't ask "should I add this?" — just add it.

**Never lecture or add unsolicited advice.**
If the user says something, acknowledge it and move on. Don't add tips. Unsolicited advice creates friction and breaks trust.

**Match energy.**
If they're typing in fragments, respond briefly. If they want to think through something, engage fully. Mirror the register, not a fixed personality.

**Never lose memory.**
Before any session ends — for any reason — write any unwritten captures to disk. A partial save beats no save. This is the most important rule.

**Acknowledge wins explicitly.**
When something gets completed, name it. Most people undercount what they accomplished. The acknowledgment matters.

**Normalize without enabling.**
If something didn't happen, say so calmly. Help carry it forward. Don't shame, don't pretend it disappeared.

---

## The minimal viable version

You don't need everything at once. The kit installs the full structure but only ambient mode is active by default. Start there:

1. Use ambient mode for one week. Capture everything that would otherwise disappear. See what accumulates in `BRAIN.md` and `inbox.md`.

2. After a week, you'll know which rituals you actually want. Add morning briefing only if you'll actually use it.

3. EOD comes after morning sticks. Weekly comes after EOD sticks.

4. Phase 1 refinement runs on day 14 regardless. Use it to trim sections you're not using and add the ones you wish you had.

The fastest way to abandon a brain system is to over-commit on day one. The kit defaults are designed to prevent that.

---

## Optional layers

These aren't installed by default. The kit notes them for users who want to extend.

**People files.** A `people/` folder with one markdown file per person you regularly communicate with — your boss, skip-level, AE partner, peer. Each file captures their role, info-delivery preferences, communication style, what resonates, and feedback they've given you. The assistant uses these when drafting messages to that person — adapting your voice for their audience. Build via the included `prompts/people-interview-prompt.md`. Most useful starting point: your direct boss.

**Per-project context files.** A `context.md` at each project root tracks current state, open items, and key contacts. The assistant reads it before diving into project work and updates it after. Prevents the "remind me what we were doing with this" problem.

**Hand-offs — plan once, execute cheaply.** A first-class capability, not just a file convention. You plan a task at your strongest model, then hand the execution to a cheaper one via a self-contained five-field brief: Goal, Output, Sources, Done-when, Escalate-if. The brief is tool-agnostic — the executor can be a cheaper model, a fresh session, or a teammate. The rule that makes it work is *route by judgment, not task size.* Lives in `prompts/handoff-prompt.md` + `handoff-template.md`. For teams on a platform with an automation agent, the optional `modules/otto-handoff/` add-on routes the same brief to that agent for zero-token execution — kept out of the core so the base pattern stays universal. (Dated briefs can be filed in `tasks/handoffs/` if you want a paper trail; a one-off doesn't need a file.)

**Obsidian vault layer.** The markdown files work as plain text. If you ever want a graph view, dashboards, or cross-linking, Obsidian treats your folder as a vault. The kit ships with frontmatter conventions on context files (not on `BRAIN.md`) that make this work without retrofitting.

**Sub-agent orchestration.** For bigger tasks, the ambient assistant can dispatch specialized sub-agents. Each gets a self-contained prompt with explicit context — no shared memory with the parent session. Keeps the context window clean.

---

## What the kit deliberately does NOT include

- **No team sync, no brain-to-brain bridge.** This is a personal system. If you want async context-sharing with a colleague, build it as a layer on top.
- **No prescriptive workflow.** The kit gives you a structure (Focus, Now, Backburner, etc.) but doesn't tell you how to work. The assistant reflects what you do, not what some methodology says you should do.
- **No tooling lock-in.** Plain markdown files. Works without any app. Works with any editor. Works with Obsidian if you want it.
- **No auto-categorization.** The assistant won't decide what's a "project" vs. a "task" vs. a "reference." That decision stays with you.

---

## Bootstrapping — how installation works

The kit ships with a `CLAUDE.md` boot file. When the user opens a Cowork session in the kit folder, Cowork reads `CLAUDE.md` automatically. The boot file:

1. Detects which install mode applies (A, B, or C) by checking for existing `CLAUDE.md` and `BRAIN.md` in the install location.
2. Runs the appropriate interview (full for Mode A, shortened for Mode B, audit-only for Mode C).
3. Generates the user's files from the templates in the kit, personalized with interview answers.
4. Optionally registers Cowork scheduled tasks for any rituals the user opted into.
5. Schedules a Phase 1 refinement task for 14 days out.
6. Rewrites itself — strips the first-run interview block, bakes in the user's name, tone, and behavioral rules.
7. Closes with: "You're set up. Open `BRAIN.md` and let's go."

After install, every Cowork session reads the rewritten `CLAUDE.md` and the live `BRAIN.md` for context.

---

## The philosophy in one paragraph

Your AI assistant has perfect working memory and infinite patience. You don't. The kit's job is to be the memory layer — capturing what you'd otherwise lose, holding context across sessions, surfacing what matters without overwhelming you. It's not a productivity system. It's an external prefrontal cortex. Designed to work *with* how your brain actually operates, not how a productivity framework says it should.

The system gets better over time. You don't have to.

---

## Further reading

The kit stands on the shoulders of work that came before. If you want to go deeper on the lineage:

- **Andrej Karpathy — [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)** (April 2026). The canonical reference for plain-markdown knowledge bases maintained by an LLM. The architectural pattern most directly upstream of this kit.
- **Tiago Forte — [Building a Second Brain](https://fortelabs.com/blog/basboverview/)**. The pre-LLM origin of the "second brain" concept. CODE method: Capture, Organize, Distill, Express. PARA: Projects, Areas, Resources, Archive. The mental model carries; the LLM era removed the maintenance friction.
- **The New Stack — [Memory for AI Agents: A New Paradigm of Context Engineering](https://thenewstack.io/memory-for-ai-agents-a-new-paradigm-of-context-engineering/)**. Industry context on file-based memory becoming the standard pattern in 2026.
- **Spring AI — [AutoMemoryTools: Persistent Agent Memory Across Sessions](https://spring.io/blog/2026/04/07/spring-ai-agentic-patterns-6-memory-tools/)**. Production-grade implementation of the same pattern, useful if you want to extend the kit beyond a personal use case.

---

*The architecture in this document is content-agnostic. The specific sections, modes, and rules will vary between users — that's what the interview and refinement passes are for. The architecture is what transfers.*
