# Hand-Off Brief

> Copy this, fill every field, hand it to a cheaper model / a fresh session / a teammate / an automation agent.
> Rule: the brief must run without a single follow-up question. If a field needs something not written here, it's underspecified.
> The two people always forget: **Done-when** and **Escalate-if.** Never skip them.

---

```
Goal:          [the objective in one line — what is being accomplished]

Output:        [the concrete thing produced — file at path X, a draft, a table, a summary]

Sources:       [what the executor must read — full file paths, links, or context pasted inline.
                No "as we discussed," no local paths a teammate can't reach.]

Done-when:     [a binary, judgment-free success state the executor can self-check.
                Bad: "when it looks good." Good: "when the file exists at X and contains sections A, B, C."]

Escalate-if:   [what to do if the first path fails — try an alternate path, or stop and report
                which step broke. Never guess silently.]
```

---

## Gate before handing off

- [ ] **Reversible?** If the task sends / publishes / deletes / overwrites, get a go-ahead first, or split build from send.
- [ ] **Self-contained?** Every source is openable by the executor — no vague names, no unreachable paths.
- [ ] **In reach?** The executor has the right model tier, access, and tools for every step.

## Route by judgment, not size

- Extraction / formatting / mechanical → cheapest model
- Drafting / synthesis with a point of view → mid-tier
- Real recommendation / customer-visible → strongest model
- Recurring, platform-backed → automation agent (optional modules)

---

*Template for the base-kit hand-off. See `prompts/handoff-prompt.md` for the full flow.*
