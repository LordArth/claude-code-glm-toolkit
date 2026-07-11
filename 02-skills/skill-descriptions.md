# Skill descriptions: the trigger

The `description` field is not documentation — **it is the trigger**. A vague description is the single most common reason a skill never fires. This one line decides whether your skill loads at the right moment or sits inert.

## What the agent sees

At startup, only each skill's `name` and `description` are loaded. When you send a request, the agent matches it against those descriptions to decide what to pull in. So the description has to answer, in the agent's "voice": *does this task look like the thing this skill is for?*

## Write it for how you'd actually ask

Bad — describes the skill to a human:

```yaml
description: A comprehensive testing utility for the project.
```

Good — describes the *trigger conditions* in the user's language:

```yaml
description: >
  Use when writing, expanding, or fixing tests. Trigger when the user
  asks for tests or coverage, mentions a failing test, or wants a
  regression test for a bug. Covers Vitest and Playwright.
```

## The formula

1. **Start with "Use when…"** and list concrete situations.
2. **Include the words users actually say** — "tests", "coverage", "failing test", "regression".
3. **Name the surface** — files, frameworks, domains it applies to.
4. **Add anti-triggers if needed** — "Do NOT use for production deploys."

## Precision cuts both ways

- **Too narrow** → it never fires because real requests don't match the exact phrasing.
- **Too broad** → it fires on unrelated tasks and pollutes context.

Aim for the description that a reasonable agent would match to *exactly* the tasks you built it for.

## Test the trigger, not just the body

After writing, throw five phrasings of the same request at it and confirm it loads. Then throw an unrelated request and confirm it *doesn't*. See [testing skills](testing-skills.md).

## Why this matters even more with many skills

With a 50-skill library, descriptions are how the agent navigates. Sloppy overlapping descriptions turn a powerful library into a coin flip about which skill loads. Treat each description like the API of the skill.
