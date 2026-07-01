# Optional Modules

> Add-ons that layer on top of the base kit. **None of these are required.** The base kit is complete and tool-agnostic without anything in this folder. Install a module only if it matches a tool you already use.

---

## Why modules exist (the architecture decision)

The base kit teaches three things that work for **everyone**, with nothing installed: memory (a folder Claude reads), scheduled rituals, and hand-offs (the five-field brief a *cheaper executor* runs — see `prompts/handoff-prompt.md`).

The hand-off is deliberately **tool-agnostic**. The executor can be a cheaper model, a fresh session, or a teammate. That universality is the whole point — the pattern has to land for someone who has none of the tools you have.

Some people also have a **platform automation agent** that can execute the same five-field brief at zero model cost. That capability is real and worth documenting — but it is *not universal*, so it does not belong in the base kit. Baking a specific platform into the core would make the kit look like it depends on that platform, and it would break the "works for everyone" promise.

So the split is:

- **Base kit** → the generic hand-off. Universal. No dependencies.
- **Modules** → the platform-specific layer, opt-in, self-contained, deletable.

**Packaging chosen: a `modules/` folder inside this same repo** (rather than a README section or a separate repo/plugin).

- A `modules/` folder keeps the base kit's core files (`CLAUDE.md`, `templates/`, `prompts/`) with **zero references to any platform** — no hard dependency, and you can delete `modules/` entirely with no effect on the kit.
- It ships in the **same clone**, so a workshop or a GitHub link points to one place. A separate repo or plugin would fragment that into two links and a second install step for a markdown add-on that doesn't need one.
- A folder signals "optional and self-contained" more clearly than a README section, which would read as if the platform were part of the core.

If a module ever grows beyond markdown (real code, its own dependencies), promote it to a standalone plugin then — not before.

---

## Available modules

| Module | For | What it adds |
|--------|-----|--------------|
| [`otto-handoff/`](otto-handoff/README.md) | Workato-platform users with the Otto agent | Sends the same five-field brief to Otto for zero-model-cost execution, plus the platform gotchas (file sharing, recipient IDs, reach limits). |

Nothing here changes the base kit. Read the base-kit hand-off first (`prompts/handoff-prompt.md`); a module only tells you how to route the same brief to a specific executor.
