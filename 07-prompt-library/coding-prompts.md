# Coding prompts

Paste-ready. Replace `<placeholders>`.

## Implement a feature

```
Implement <feature> in <file/module>.
Requirements:
- <requirement 1>
- <requirement 2>
Constraints: follow the existing conventions in this repo; no new dependencies
without asking; add a test proving it works; run the tests before you finish.
Show me the plan first if this touches more than 2 files.
```

## Explain code

```
Explain <file/function>. Cover: what it does, how it fits the larger system,
any non-obvious decisions, and anything that looks buggy or fragile.
Assume I'm a competent dev seeing this for the first time.
```

## Convert / port

```
Port <source> from <lang A> to <lang B>. Preserve behavior exactly.
Use idiomatic <lang B> — don't transliterate. Note anywhere the languages
differ enough that behavior might subtly change, and how you handled it.
```

## Optimize (only with a target)

```
<function> is too slow on <input profile>. Profile the hot path, identify
the bottleneck, and propose the change with the best payoff-to-risk ratio.
Preserve behavior; prove it with the existing tests. Don't micro-optimize
things that don't matter.
```

## Add types / harden

```
Add strict types to <module> and eliminate any `any`. Where inputs cross a
trust boundary, add validation. Don't change runtime behavior; the tests
must still pass.
```

## Scaffold

```
Scaffold <thing: a REST resource / a CLI command / a React component> named
<name>, matching this repo's existing patterns. Include the test file.
Wire it up so it's reachable, but leave the business logic as clearly marked
TODOs for me to fill in.
```

## Tip

For any of these, a [verification path](../01-prompt-engineering/anti-patterns.md) ("run the tests") turns a guess into a checked result. Prompts without one are hypotheses.
