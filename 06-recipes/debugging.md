# Recipe: Debugging

**Goal:** go from symptom to root cause to minimal fix — with a test that stops it coming back.

**Engine:** a clear bug with a repro → GLM. A subtle, repro-less, or cross-system bug → Claude (sustained multi-step reasoning is its strength).

## Give it the evidence, then structure the reasoning

```
Bug: <observed behavior> vs <expected behavior>.
Repro: <steps, or the failing input>.
Here is the relevant code and the error/stack trace: <paste or point to files>.

Debug this methodically:
1. Restate observed vs expected precisely.
2. List the 3 most likely causes, ranked by how well they fit the evidence.
3. Investigate the top candidate (read the code / add a check).
4. Propose the MINIMAL fix.
5. Add a regression test that fails before the fix and passes after.
Don't change unrelated code.
```

The numbered procedure is doing real work — it stops the model from lunging at the first plausible cause. See [chain of thought](../01-prompt-engineering/chain-of-thought.md).

## When there's no clean repro

```
I can't reliably reproduce this. Help me instrument it: what logging or
assertions would confirm or rule out each hypothesis? Give me the smallest
changes to gather evidence, and what each outcome would tell us.
```

Turn a fuzzy bug into an evidence-gathering plan. This is where a frontier model pays off.

## Prove the fix

Always end with the regression test. "It should work now" is a hypothesis; a failing-then-passing test is proof. Without it you've possibly moved the bug, not killed it.

## Gotchas

- **Feed it the trace and a repro.** Debugging blind is guessing; debugging with evidence is engineering.
- **Resist the first fix.** Ask "is this the root cause or a symptom?" Band-aids on symptoms breed sequels.
- **Constrain the blast radius.** "Don't change unrelated code" — debugging sessions are where scope creep sneaks in.
