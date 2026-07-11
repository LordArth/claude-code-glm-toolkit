# Chain of thought

For anything involving reasoning — math, debugging, multi-step decisions — quality goes up when the model works through the problem before committing to an answer. You're trading a few tokens for correctness.

## The simplest version

Append:

```
Think step by step before giving your final answer.
```

Or structure it explicitly:

```
First, in <scratchpad>, work through the logic.
Then, in <answer>, give only the final result.
```

The `<scratchpad>` / `<answer>` split lets you keep the reasoning out of the user-facing output while still getting its benefit.

## Why it works

Generating the intermediate steps conditions the final tokens on actual reasoning rather than a snap guess. It's the difference between "show your work" and "just write the number."

## When to use it

- Multi-step math or logic.
- Debugging (symptom → hypotheses → test → conclusion).
- Anything where a wrong answer is expensive and the path isn't obvious.

## When to skip it

- Simple lookups or formatting where reasoning adds latency and cost for nothing.
- Cases where you'll use a dedicated thinking/reasoning mode instead (many harnesses and models expose one).

## Structured reasoning beats vague "think harder"

Give the *shape* of the reasoning when you can:

```
Debug this by: (1) restating the observed vs expected behavior,
(2) listing the 3 most likely causes, (3) picking the one the
evidence best supports, (4) proposing the minimal fix.
```

A named procedure produces more reliable reasoning than a generic "be thorough."

## Portability & reasoning effort

Both Claude and GLM benefit from explicit reasoning structure. GLM in particular often improves markedly when you spell out the steps rather than trusting it to invent the right procedure. Some GLM configs also expose a reasoning-effort setting — use higher effort for architecture and hard bugs, lower for routine edits.
