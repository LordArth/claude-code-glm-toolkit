# Progressive disclosure

This is the mechanic that makes skills scale. It's why you can install dozens of skills and pay almost nothing for the ones you aren't using.

## Three levels of loading

**Level 1 — Metadata (always).** At startup, only the `name` and `description` of every skill load into context — a line or two each. Enough for the agent to know the skill *exists* and *when* it applies.

**Level 2 — Instructions (on match).** When your request matches a description, the agent reads the `SKILL.md` body into context and follows it.

**Level 3 — Bundled files (on reference).** If the instructions point to `forms.md` or a schema, the agent reads *those* only when the specific task needs them. A skill can bundle dozens of reference files with no context penalty for the ones it doesn't touch.

## Why it beats the alternatives

- **vs. a giant `CLAUDE.md`:** `CLAUDE.md` is loaded on *every* turn, so everything in it is paid for constantly. A 5,000-line `CLAUDE.md` slows every interaction. Fifty skills don't, because they're dormant until relevant.
- **vs. pasting docs each time:** reference material in a skill costs zero tokens until accessed. Bundle comprehensive API docs, large examples, whatever — no standing cost.

## Design implications

1. **Keep `SKILL.md` lean; push detail into referenced files.** The body should be the map; the bulky material lives in level-3 files.
2. **Split mutually-exclusive paths.** If two workflows are rarely used together, separate files keep each context focused.
3. **Let the description carry the routing.** Since level 1 is all the agent sees upfront, the description does the heavy lifting.

## The payoff

You get a library that's simultaneously **comprehensive** (everything's there) and **cheap** (nothing loads until needed). That's the whole reason to build many small skills rather than one enormous instruction file.
