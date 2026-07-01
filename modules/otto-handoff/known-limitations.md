# Otto Hand-Off — Known Limitations

> The specific things that break when a platform agent is the executor, and the workaround for each. Living doc — add findings as you hit them.
> Companion: `otto-protocol.md`.

---

**Local file paths don't work.** Otto runs on the platform, not your laptop — a local path stalls it. → Put the file in shared cloud storage first, share it to the agent's service account, and put the *URL* in `Systems`.

**Vague recipients don't resolve.** "The team," "Mike's group," "the internal folks" mean nothing to Otto. → Always use explicit user IDs and channel IDs. Look them up before writing the brief.

**Freeform messages under-trigger.** A conversational ask without the five fields may be interpreted loosely or not acted on. → Always use the five-field format, even for "quick" asks. It also reliably triggers Otto's brief-back.

**No `Done-when` = no confirmation.** Without a binary success state, Otto can't self-check and either over-reports or stops to ask. → Make `Done-when` binary and judgment-free ("file exists at URL and contains string X"), never "when it looks good."

**No `Escalate-if` = silent failure.** Without an error path, Otto guesses a wrong turn or stops with no signal. → Every brief gets an explicit failure instruction (retry once, then report; or stop and name the step).

**Auth gaps surface mid-task.** OAuth or tool access isn't checked until the tool is called — a six-step task can die at step four after earlier irreversible steps. → For any new surface, run one minimal capability test first. Skip the test only for well-traveled surfaces.

**No session memory.** "The version we landed on," "as we discussed" — Otto has none of your session's context. → Every brief is fully self-contained; summarize any decision inline rather than referencing it.

**Long conditional chains compound errors.** More than ~4 sequential dependencies get fragile; an error at step 3 invalidates the rest. → Break into discrete briefs, or checkpoint between phases, or keep the branching logic in your own session and hand Otto only the clean execution slice.

**Irreversible actions need a human gate.** Otto mid-task shouldn't be the first moment you learn something's about to send. → Gate at the brief-writing stage: add "confirm before [action]" or split build from send.

**Reads require channel membership.** A correct channel ID in `Systems` still fails if Otto isn't a member — reading and posting are different capabilities. → Add Otto to the channel first, or read it yourself and paste the content into the brief as a payload.

**Otto acts under your identity for storage.** Files it creates are owned by you, and it can't share to people outside your directory. → Write `Done-when` so Otto's job ends at create + internal-share; you do any external send. Expect and clear the first storage-write approval prompt.

---

*Every entry is a case where a platform executor differs from a cheaper model in a fresh session. The base-kit hand-off assumes none of these — that's why it's the universal default.*
