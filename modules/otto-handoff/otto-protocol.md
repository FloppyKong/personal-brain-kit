# Otto Hand-Off Protocol

> The SOP for routing a hand-off to Otto, Workato's platform automation agent.
> Companion: `known-limitations.md`. Base pattern: `../../prompts/handoff-prompt.md`.

---

## Why route to Otto

Your own session is the cockpit — judgment, exploration, one-off builds. Otto is the platform — deterministic execution, recurring tasks, hosted artifacts, zero model-token cost. The hand-off between them is the highest-leverage move in the whole routing strategy: a clean brief costs you about one turn and buys platform execution for free.

A bad brief means Otto guesses, stalls, or executes the wrong thing with no error path. The five-field brief is the difference.

---

## The five-field brief (same five, platform-tuned)

```
Goal:        [the objective in one line]
Output:      [the concrete artifact — file in shared storage at URL, published page at URL,
              message in channel [ID], ticket in project [KEY]]
Systems:     [named systems + IDs — storage folder IDs, channel IDs, user IDs, record IDs.
              Never a local file path — Otto can't reach your laptop.]
Done-when:   [binary, self-checkable success state]
Escalate-if: [alternate path on failure, or stop and report which step broke]
```

`Sources` becomes `Systems` here because a platform agent needs *addresses it can reach*, not files on your machine. Everything else is identical to the base-kit brief.

---

## The flow

1. **Spec in your session.** Write the five fields. Read it back as if you were Otto with zero context — if anything needs to be looked up, it's underspecified.
2. **Gate — three checks.**
   - *Reversibility:* any send / publish / delete / update? Get explicit confirmation before handing off, not mid-task.
   - *Context-completeness:* can Otto resolve every reference? Local paths, vague names, "the team" all fail. Fix them first (upload the file, look up the ID).
   - *Reach:* will every system be reachable at run time — right access, right membership, no missing auth at step four? For a brand-new surface, run one minimal capability test before the real task.
3. **Send the brief to Otto** the way you normally message it (`[agent DM ID]`). Jump straight into the brief — no greeting, keep it direct.
4. **Brief-back.** Before it executes, ask Otto to restate its interpretation in one paragraph. Catches mismatches in about 30 seconds.
5. **Checkpoint long chains.** For more than ~3 sequential steps, have Otto surface progress between phases rather than running blind end to end.
6. **Otto executes on-platform.** Your job ended at the spec.
7. **Verify against `Done-when`** yourself. Don't assume success because Otto said done.

---

## File sharing (the part that trips everyone)

Otto cannot open local paths. A file has to be in shared cloud storage (or a hosted URL) before Otto can use it.

- Put the file in your cloud drive, then **share it to Otto's platform service account** (`[agent service account]`) with read (or write, if Otto edits it). A domain-shared folder is a workable fallback.
- Put the resulting **URL in `Systems`** — never the local path.
- **Handing over several files at once:** concatenate them into one document with `--- FILE: <name> ---` separators and share that single doc. Cleaner than many links.
- **Files Otto creates are owned by *your* identity**, because it acts under your delegated auth. Build that into `Done-when` (e.g., "Otto creates the file and shares it to the service account; you share it onward").
- Expect an approval prompt on Otto's first storage write in a task. That's a gate, not a failure.

---

## Recipient precision

Vague recipients fail. Always use IDs, never display names:

- **Channel ID** for channels — and confirm Otto is a *member*; a channel ID is not access (Otto can post to channels it's in, but can't read ones it isn't).
- **User ID** for direct messages.
- **Group-DM membership is not transitive** — a group that includes person A may not include person B. Look it up.
- Otto can't message people outside your directory. Artifacts for external recipients come back to you to send onward.

Keep a small table of the IDs you use most in your own private notes (not in a public copy of this module).

---

## Otto's reliable vs. weak surfaces

**Reliable:** file creation + publishing to a hosted URL, structured data read/write, scheduled execution, cross-system lookups, posting to channels it's in, calendar and email draft/send.

**Keep in your own session instead:** reading channels Otto isn't in, chains with more than ~4 conditional dependencies, tasks needing visual or subjective judgment ("make this cleaner"), live web state with no API, long browser-automation sequences, cross-session work with no anchored project.

---

## Copy-paste starters

**Share a file to a channel or DM**
```
Goal: Share [file name] with [recipient(s)] in [channel/DM].
Output: A message in [channel ID] with the storage link and a one-line description.
Systems: Source file [storage URL]; target [channel ID]; recipients [user IDs].
Done-when: The message is visible in [channel ID] with the link, and Otto DMs you the permalink.
Escalate-if: If the file is inaccessible or the post fails, DM you the exact error before retrying.
```

**Build and host an artifact**
```
Goal: Build a [one-pager / report / dashboard] on [topic] and host it.
Output: Hosted page at [URL] plus a take-home file in the thread.
Systems: Source content [storage URL]; brand [light / your brand]; delivery [channel ID + message ref].
Done-when: The hosted URL returns 200 and renders all [N] sections; Otto DMs you the URL.
Escalate-if: If a source is missing or a section can't render, stop and report which one.
```

**Structured data pull + write-out**
```
Goal: Pull [what data] from [system] and write it to [destination].
Output: [file at storage URL / message in channel / ticket in project].
Systems: Source [system + query]; destination [folder ID / channel ID / project key]; scope [filter].
Done-when: The destination contains [N rows / the ticket exists]; Otto DMs you confirmation.
Escalate-if: If the query returns 0 results or an auth error, DM you the raw error before retrying.
```

**Scheduled / recurring task**
```
Goal: Run [task] on [schedule].
Output: [message in channel / email / file updated].
Systems: Sources [named systems already connected]; destination [ID].
Done-when: First run completes and output appears; a brief summary is DMed to you after each run.
Escalate-if: If a source is unreachable, skip it and note the gap; DM you if 2+ runs fail.
```

---

*The brief is the same one from the base kit. This module only handles what a platform executor needs that a model in a fresh session doesn't.*
