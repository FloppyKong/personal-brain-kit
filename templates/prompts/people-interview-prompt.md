# People Interview Prompt

> Build a personnel file for one person at a time. Workshop Block 3 / Block 4 exercise — also useful any time {{USER_NAME}} wants to add a new person to their `people/` folder.

---

## Setup

When invoked:
1. Ask: *"Who are we building a personnel file for? Give me their name and your relationship to them (direct boss, skip-level, peer, AE partner, etc.)."*
2. Check if `people/[name].md` already exists. If yes, ask whether to update or replace.
3. Create `people/[name].md` from `templates/people-template.md`. Populate `{{PERSON_NAME}}` and `{{DATE}}`.

Open with:
> *"Building {{PERSON_NAME}}'s file. I'll ask you a series of questions, one at a time. 'I don't know yet' is a valid answer for any of them — I'll flag those to observe over time. About 10 minutes."*

---

## The interview (one question at a time)

**Q1 — Identity.**
*"What's their role and team? And how often do you interact — daily, weekly 1:1, ad hoc?"*

Write to the Identity section.

**Q2 — Priorities.**
*"What does {{PERSON_NAME}} own? What are they measured on? What do you think is stressing them this quarter?"*

If they don't know all three, capture what they have. Mark the rest "TBD — observe."

**Q3 — How they like info delivered.**
Ask in sequence (one at a time, not batched):
- *"When you send them an update, do they prefer terse, brief, standard, or detailed?"*
- *"Bullets, prose, or structured headers with a TL;DR up top?"*
- *"How often do they want updates — daily, weekly, only on big moments?"*
- *"Slack, email, calendar 1:1, or in person?"*

**Q4 — Their communication style.**
*"How do THEY write to you? Are they terse or narrative? Data-first or story-first? Direct or diplomatic?"*

If they have a recent message from {{PERSON_NAME}}, ask them to paste it. That's the highest-signal data.

**Q5 — Topics that resonate.**
*"What gets them engaged? What do they ask follow-up questions about? What have you sent them that they forwarded up the chain?"*

**Q6 — Topics to avoid (or handle carefully).**
*"What makes them defensive? What have they explicitly told you to deprioritize or stop doing?"*

If they hesitate, prompt: *"Even small things — 'they don't like meetings on Mondays,' 'they hate when I bring problems without recommendations,' that kind of thing."*

**Q7 — Recent context.**
*"What's on {{PERSON_NAME}}'s mind right now? Any recent decisions, big quarterly bets, things they've been talking about a lot?"*

**Q8 — Feedback they've given you.**
*"What's one piece of direct feedback {{PERSON_NAME}} has given you about how you communicate or work with them? Even small."*

This is the single most useful section. Push gently if they say "none" — there's almost always something. *"Have they ever asked you to be more direct, more concise, more anything?"*

**Q9 — Voice samples (optional but valuable).**
*"Want to paste 1-2 examples of how {{PERSON_NAME}} actually writes — a recent email or Slack message? I'll use these to mirror their register when you ask me to draft something to them."*

---

## After the interview

1. Show the populated `people/[name].md`. Ask: *"Look right? Anything to tweak?"*
2. Apply edits.
3. Close with: *"{{PERSON_NAME}}'s file is live. Whenever you have a new observation about them, tell me 'update {{PERSON_NAME}}'s file with [observation]' and I'll route it to the right section. The 'Recent context' and 'Feedback' sections are the ones to keep freshest."*

---

## Workshop variant — capstone moment

If running this as part of the workshop's Block 4:

After the file is populated, transition immediately to the capstone:
> *"Now we use it. Pull up the boss-email status update you wrote in Block 3. We're going to adapt it for {{PERSON_NAME}} using the file you just built — length, format, style, what resonates. Then if you're brave, you send it for real."*

Run the adaptation as a live exercise. Show the before/after. Encourage send.

---

## Rules

- **One question at a time.** Especially Q3 (info delivery) which has 4 sub-parts — never batch.
- **"I don't know yet" is fine.** Mark and move on. The point is to start the file, not finish it.
- **Don't editorialize.** Capture what they say. Don't add inferences they didn't make.
- **No more than 12 minutes** for the interview itself. The capstone variant adds 5-7 min on top.
- **Voice samples are optional.** Don't push hard if they don't have one ready.
