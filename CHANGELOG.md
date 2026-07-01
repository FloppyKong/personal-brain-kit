# Changelog

All notable changes to the Personal Brain Kit are documented here.

The kit follows [Semantic Versioning](https://semver.org/) where major versions reflect breaking changes to the architecture, minor versions add features, and patches fix prompts or templates.

---

## [1.1.0] — 2026-07-01

Adds the third superpower — hand-offs — to the base kit, and an optional-modules layer.

### Added
- **Hand-off prompt** (`prompts/handoff-prompt.md`) — the tool-agnostic "plan once, execute cheaply" flow. Plan at your strongest model, hand execution to a cheaper one via a self-contained five-field brief (Goal, Output, Sources, Done-when, Escalate-if). Executor can be a cheaper model, a fresh session, or a teammate. Core rule: route by judgment, not task size.
- **Hand-off template** (`handoff-template.md`) — the copy-paste five-field brief with the pre-hand-off gate (reversibility / self-containment / reach) and the routing table.
- **Optional modules layer** (`modules/`) — opt-in add-ons that ship in the clone but are never written into an install. Includes `modules/README.md` documenting the base-vs-module architecture decision.
- **Otto hand-off module** (`modules/otto-handoff/`) — routes the same five-field brief to a platform automation agent (Otto) for zero-token execution, with the platform-specific gotchas (file sharing, recipient IDs, reach limits). Sanitized for public use — fill in your own IDs.

### Changed
- Boot file (`CLAUDE.md`) now generates the hand-off prompt + template on install (Mode A steps 9–10); explicitly does **not** copy `modules/` into installs.
- Ambient prompt gains a hand-off row in the "other modes you can invoke" table.
- README and seed.md document hand-offs as a first-class capability and explain the optional-modules split.

### Design decision
- **Base kit stays tool-agnostic.** The generic model-to-model hand-off is core (works for everyone, no dependencies); the platform-specific Otto layer is an optional, self-contained, deletable module — packaged as a `modules/` folder in the same repo rather than a README section or a separate plugin, so the core has zero platform dependency while the clone stays a single install. Rationale in `modules/README.md`.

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
