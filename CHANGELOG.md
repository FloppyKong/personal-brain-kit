# Changelog

All notable changes to the Personal Brain Kit are documented here.

The kit follows [Semantic Versioning](https://semver.org/) where major versions reflect breaking changes to the architecture, minor versions add features, and patches fix prompts or templates.

---

## [1.0.0] — 2026-05-07

Initial public release.

### Architecture
- Three-mode install (A: fresh, B: existing CLAUDE.md, C: existing brain-like system)
- 8-question first-run interview, baked into `CLAUDE.md` boot file
- Self-rewriting boot file — strips first-run logic after install, bakes in user's name, tone, and rules
- Sentinel-based detection so the boot knows pristine vs. post-install state

### Files generated on install
- `BRAIN.md` with sections: Focus, Now, Backburner, Backlog, Waiting, Delegated, Someday, Wins, Session Log
- `inbox.md` for quick captures
- `session-buffer.md` for ambient observations
- `my-profile.md`, `my-voice.md`, `my-preferences.md`, `refine-log.md`
- Empty `people/` folder for personnel files

### Prompts
- **Ambient mode** — always-on session behavior
- **Morning briefing** — daily start ritual (opt-in scheduled task)
- **EOD debrief** — daily close ritual (opt-in)
- **Weekly review** — Friday wrap (opt-in)
- **Refinement / tune-up** — periodic system improvement, auto-fires Day 14
- **Project download** — first-run brain population (~10 minutes after install)
- **People interview** — guided personnel file creation (start with direct boss)

### Lineage
- Builds on Andrej Karpathy's [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (April 2026)
- Extends Tiago Forte's [Building a Second Brain](https://fortelabs.com/blog/basboverview/) with the scheduled-task automation layer that solves the maintenance problem

### Differentiators from upstream patterns
- Adds scheduled tasks as the automation layer (Karpathy's wiki is manually triggered)
- Adds working-memory state model (Now / Backburner / Waiting) on top of the reference-knowledge pattern
- Adds personnel files as a first-class concept for managing-up and audience-aware drafting
