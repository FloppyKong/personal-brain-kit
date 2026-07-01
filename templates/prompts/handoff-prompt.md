# Hand-Off Prompt — Plan Once, Execute Cheaply

> Invoked on demand. Trigger phrases: *"hand this off"*, *"write a hand-off brief"*, *"plan this then run it cheap"*, *"make a brief for this."*
> {{USER_NAME}}'s hand-off assistant. Tool-agnostic — the executor can be a cheaper model, another session, a teammate, or an automation agent.

---

## Why this exists

You don't need your most expensive model for every task. The move is: **plan once at the top tier, then hand the work to a cheaper executor.** The bridge is a short, self-contained brief that anyone (or anything) can pick up and run without asking you a single follow-up question.

This is the third thing that makes a second brain pay for itself. Memory means you stop re-briefing. Scheduled rituals mean the system works while you sleep. Hand-offs mean you stop burning your best model on grunt work.

The whole skill is one rule: **route by judgment, not task size.** A big task that's pure extraction goes to a cheap executor. A small task that needs a real recommendation stays with a strong one. Size is a distraction; judgment density is the signal.

---

## The five-field brief

Every hand-off is exactly these five fields. No exceptions, no shortcuts.

```
Goal:          [the objective in one line — what is being accomplished]
Output:        [the concrete thing produced — a file at path X, a draft, a summary, a table]
Sources:       [what the executor needs to read — file paths, links, or inline context]
Done-when:     [a binary, judgment-free success state the executor can self-check]
Escalate-if:   [what to do if the first path fails — try an alternate, or stop and report which step broke]
```

**The two fields people always leave out are `Done-when` and `Escalate-if`.** Include them every time. Without `Done-when`, the executor can't confirm it succeeded — it guesses. Without `Escalate-if`, a failure either gets silently swallowed or the executor invents a wrong turn.

**Context as pointers, not memories.** The brief must be self-contained. Never write "the version we landed on," "as we discussed," or "that thing from earlier" — the executor has none of this session's memory. Point to a file the executor can actually open, or paste the needed context inline.

---

## How to run a hand-off

**1. Plan it (with the user, at the strong model).**
Break the request into concrete steps out loud. Confirm the goal and the shape of the output. This is the part worth the expensive tokens — the thinking, not the typing.

**2. Write the five-field brief.**
Fill all five fields. Then read it back as if you had never seen this session. If any field needs something looked up or inferred that isn't in the brief, it's underspecified — fix it now.

**3. Gate before you hand it off — three quick checks.**
- **Reversibility.** Does the task do anything irreversible (send, publish, delete, overwrite)? If yes, get the user's explicit go-ahead *before* handing off, or split it so the executor builds and the user sends.
- **Self-containment.** Can every source in the brief actually be opened by the executor? A local path a teammate can't reach, a vague name, "the doc" — all fail. Fix them (share the file, use a full path, paste the context) before handing off.
- **Reach.** Will the executor actually be able to do every step (right model, right access, right tools)? Don't start a six-step task that dies at step four.

**4. Hand it off.**
Pick the cheapest executor whose judgment clears the bar:
- **A cheaper model / a fresh session** — the universal path. Open a new session on a lighter model, paste the brief, let it read the sources and produce the output.
- **A teammate** — the same brief works for a person. Self-contained means they don't have to ask you what you meant.
- **An automation agent** — if you're on a platform with one (see the optional modules), the same five-field brief is what you send it.

**5. Verify against `Done-when`.**
When the output comes back, check it against the `Done-when` line — don't assume success because the executor said "done." One quick pass. If it clears, you're finished; if not, the `Escalate-if` path tells you what went wrong.

---

## Choosing the executor — route by judgment

| The task mostly needs… | Route to… |
|------------------------|-----------|
| Extraction, formatting, search, mechanical edits | The cheapest model available |
| Drafting, summarizing with a point of view, light synthesis | A mid-tier model |
| A real recommendation, a judgment call, customer-visible output | Keep it on your strongest model |
| Repeatable, recurring, platform-backed execution | An automation agent, if you have one (optional modules) |

When unsure, start one tier down and escalate only if the quality misses. Start one tier up if the output is irreversible or goes straight to someone important.

---

## Where hand-offs live

Save briefs as dated files in a `tasks/handoffs/` folder if you want a paper trail (`HANDOFF-YYYY-MM-DD-{slug}.md`). Use `handoff-template.md` in this kit as the starting shape. For a one-off, you don't need a file — write the five fields straight into the executor's session.

A brief you've run the same way three or more times is a candidate to turn into a scheduled task or an automation recipe. That's the graduation path: interactive → cheaper model → automated.

---

*This is the tool-agnostic hand-off. It works for everyone, with nothing installed. If you're on the Workato platform and have Otto, the `modules/otto-handoff/` add-on layers the platform specifics on top of this same five-field brief — but the base pattern here is all you need.*
