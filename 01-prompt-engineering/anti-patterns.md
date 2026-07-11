# Anti-patterns

Things to stop doing. Each of these quietly costs you quality, tokens, or both.

## 1. Vague instructions dressed up as specific ones

"Make it better" / "optimize this" / "clean it up" — better by what measure? State the target: faster, shorter, more readable, fewer allocations.

## 2. Piling on superlatives instead of constraints

"You are an elite genius expert" adds nothing. "Prioritize correctness over cleverness; flag anything untested" adds everything. Spend words on constraints, not flattery.

## 3. Negative-only instructions

"Don't be verbose, don't use jargon, don't hedge" leaves the model guessing what to *do*. Pair every "don't" with the positive behavior you want, or just state the positive.

## 4. Burying the instruction in the middle

Long context with the actual ask sandwiched in paragraph four. Put data first, instruction last, so the task is fresh when generation begins.

## 5. One giant prompt for a multi-step job

If a task has distinct phases (research → design → implement → verify), a single mega-prompt muddles them. Break it up, or use [subagents](../04-claude-code-workflows/subagents.md) for isolation.

## 6. No verification path

Asking for code with no way for the model (or you) to check it. Always pair generation with a test, a runnable example, or explicit review criteria.

## 7. Contradicting yourself

"Be thorough" + "keep it to one line." Conflicting instructions produce unpredictable output. Resolve the tension before you send.

## 8. Stuffing reference material into every prompt

If you're pasting the same 500 lines of API docs each time, that belongs in a [skill](../02-skills/) that loads on demand — not in your context window on every turn.

## 9. Trusting output you didn't constrain

Unconstrained format drifts; unconstrained length balloons. If a downstream system consumes it, pin the shape hard.

## 10. Not iterating on the spec

When output is wrong, people re-roll the same prompt hoping for luck. Fix the specification instead — 90% of "bad model" moments are under-specified asks.
