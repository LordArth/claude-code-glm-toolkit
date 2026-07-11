# Role & persona

Assigning a role — "you are a senior security engineer" — can sharpen output by activating relevant priorities and vocabulary. But it's often overrated. Know when it earns its keep.

## When role assignment genuinely helps

- **It sets priorities.** "Senior security reviewer" makes the model weight injection, authz, and secret-handling higher. That's a real behavioral shift.
- **It sets register.** "Explain to a non-technical stakeholder" changes vocabulary and depth appropriately.
- **It disambiguates scope.** "As a technical writer, not a coder" tells it to produce docs, not patches.

## When it's just theater

- **"You are the world's best 10x genius programmer."** Superlatives don't add capability; they add noise. The model isn't sandbagging by default.
- **Role instead of specifics.** A persona is not a substitute for stating the actual constraints. "Act as a DBA" plus no schema still can't design your indexes.

## The better framing: priorities and constraints

Instead of leaning on a persona to imply what you want, state it:

```
Review this PR. Prioritize, in order: correctness, security, then readability.
Flag anything that could panic or leak. Ignore style nits — a linter handles those.
```

That does everything a "senior reviewer" persona was gesturing at, explicitly.

## Rule of thumb

Use a role to set **perspective and priorities** in one line. Then spend your tokens on **concrete constraints, context, and examples** — that's where the quality actually comes from.
