# Module: Otto Hand-Off

> **Optional. Workato-platform only.** Skip this entire folder if you don't have Otto. The base kit's hand-off (`prompts/handoff-prompt.md`) works for everyone without it.

---

## What this is

Otto is Workato's platform automation agent. It runs on the platform (not your laptop), executes deterministic and recurring work, hosts artifacts, and costs **zero model tokens**. If you have Otto, it's the cheapest possible executor for a hand-off.

This module is the platform-specific layer on top of the base-kit hand-off. **The brief is identical** — the same five fields (Goal, Output, Sources, Done-when, Escalate-if). This module only covers what changes when the executor is a platform agent instead of a cheaper model or a teammate:

- Otto can't see your local files — sources have to be in shared cloud storage first.
- Otto can't resolve vague names — recipients and channels need explicit IDs.
- Otto reads only channels it's a member of, and acts under *your* identity for cloud storage.

## When to route a hand-off to Otto

Use the base-kit routing rule (*route by judgment, not size*), then pick Otto when the task is:

- Deterministic execution — file creation, publishing, structured data pull/write
- Recurring / scheduled work
- Cross-system lookups the platform already connects to
- Posting to a channel Otto belongs to

Keep it on a model (in your own session) when the task needs subjective or visual judgment, reads a channel Otto isn't in, or chains many conditional steps.

## Files in this module

- `otto-protocol.md` — the full SOP: the five-field brief as Otto receives it, the gate checks, the file-sharing pattern, and copy-paste brief starters.
- `known-limitations.md` — the specific things that break with a platform executor, and the workaround for each.

---

## Install

There's nothing to install. This is reference. Read `otto-protocol.md`, fill in your own platform IDs where the templates say `[ ]`, and send the brief to Otto the way you already message it.

*Placeholders in this module (`[agent DM ID]`, `[channel ID]`, `[agent service account]`) are intentional — fill them with your own workspace's values. Keep real IDs out of any copy you publish.*
