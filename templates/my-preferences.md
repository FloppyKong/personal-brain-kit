# My Preferences (Global)

> Paste the block below into **Claude → Settings → Profile**. It applies everywhere — not just this folder.
> Keep it under 10 lines. Short and specific beats long and vague.

---

```
I'm {{USER_NAME}}, {{USER_ROLE}} at {{USER_COMPANY_TEAM}}. {{USER_DAY_TO_DAY_SHORT}}

{{TONE_PREFERENCE_LINE}}

{{NEVER_WANT_LINES}}

{{WORKFLOW_RULE}}
```

---

## How this gets generated

The boot interview pulls from your profile, voice, and ritual answers and produces this 7-10 line block. It's a copy-paste artifact. The boot will display it in chat at the end of install — copy it then.

If you change roles, change companies, or your tone preferences shift, regenerate it by saying "rebuild my preferences block" in any session.

## What goes in vs. what stays in BRAIN.md

- **Preferences block (this file)** — global identity, format prefs, never-want rules, one workflow rule. Pasted into Claude Settings. Applies to every Claude conversation everywhere.
- **`BRAIN.md`** — your working state. Specific to this project folder. Read at the start of every session in this folder.

The two don't overlap. The preferences block tells Claude *who you are and how you work*. `BRAIN.md` tells Claude *what's in flight right now*.
