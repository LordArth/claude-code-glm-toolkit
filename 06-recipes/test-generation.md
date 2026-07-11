# Recipe: Test generation

**Goal:** tests that catch real bugs, not tests that inflate a coverage number.

**Engine:** GLM is well-suited — short-loop and verifiable. Encode your conventions in a [skill](../02-skills/skill-examples.md) so you never re-explain them.

## The prompt

```
Write tests for <module/function>. Framework: <Vitest/pytest/...>.
Cover:
1. The happy path.
2. The two most likely failure modes.
3. One edge/boundary case (empty, null, max, off-by-one).
Do NOT test trivial getters or restate the implementation.
Name each test as a behavior statement. Run the suite and fix until green.
```

## Make it stick with a skill

Instead of pasting conventions every time, create a `test-writer` skill (see [examples](../02-skills/skill-examples.md)) that encodes framework choice, mocking policy, and naming. Then just: "write tests for `parseInvoice`."

## Raise the bar: adversarial tests

```
Now try to break <function> with hostile inputs: malformed data, unicode,
huge values, concurrent calls. Add tests for any real bug you find, and
fix the bug.
```

This finds issues that happy-path tests never will.

## Gotchas

- **Beware tests that just mirror the code** — they pass forever and prove nothing. Ask for behavior-level tests.
- **Give it a real run.** "Run the tests and fix until green" turns guesses into verified passes. Without a verification path, generated tests are a hypothesis.
- **Don't chase 100% coverage.** Coverage is a floor, not a goal. A few sharp tests on the risky paths beat a wall of trivial ones.
