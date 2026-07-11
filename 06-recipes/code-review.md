# Recipe: Code review

**Goal:** a review pass that surfaces real problems — correctness, security, and clarity — not a pile of style nits a linter should catch.

**Engine:** GLM handles high-volume review passes well and cheaply; escalate a genuinely subtle or high-stakes review to Claude.

## The prompt

```
Review this diff. Prioritize in order:
1. Correctness — logic errors, unhandled cases, race conditions.
2. Security — injection, broken authz, secret handling, unsafe input.
3. Clarity — only where it genuinely hurts maintainability.
Ignore formatting and style; a linter handles those.
For each issue: file:line, severity (blocker / warn / nit), and the
minimal fix. End with a one-line verdict: ship / fix-first / discuss.
```

## Wire it into your flow

- As a [skill](../02-skills/skill-examples.md) (`security-review`) that auto-loads on auth/payment changes.
- As a [headless CI step](../04-claude-code-workflows/headless-automation.md): `git diff main | claude -p "<review prompt>"`, posted as a PR comment.

## Ground it in the diff

```
## Diff
!`git diff main..HEAD`
```

Injecting the real diff keeps the review grounded in actual changes rather than what the model imagines the code looks like.

## Gotchas

- **Kill the nit flood.** Explicitly say "ignore style." Otherwise you drown in trivia and miss the blocker.
- **Force prioritization.** "Blockers only" for a fast pass; full severity ladder for a thorough one.
- **It's a second pair of eyes, not the last.** Agent review augments human review; it doesn't replace judgment on high-stakes merges.
- **Demand specificity.** `file:line` and a concrete fix, not "consider improving error handling."
