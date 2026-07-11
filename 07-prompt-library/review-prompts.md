# Review prompts

## General review

```
Review this <diff/file>. Prioritize: correctness, then security, then
clarity. Ignore style (a linter handles that). For each issue give
file:line, severity (blocker/warn/nit), and the minimal fix.
End with a verdict: ship / fix-first / discuss.
```

## Security pass

```
Security review of <target>. Check, in priority order:
1. Injection (SQL, command, template) and unsafe deserialization.
2. Broken authorization — missing ownership/permission checks.
3. Secret handling — hardcoded keys, secrets in logs/errors.
4. Unvalidated input crossing a trust boundary.
For each finding: location, severity, exploit sketch, and fix. Ignore style.
```

## Performance pass

```
Review <target> for performance. Flag: N+1 queries, unnecessary allocations
in hot paths, blocking calls on the critical path, and accidental O(n^2).
For each: where, why it matters, and the fix. Don't flag things that won't
show up under realistic load — say so if the code is fine.
```

## API design review

```
Review this API surface for <module>. Assess: naming clarity, consistency,
error handling, and how it'll feel to a caller who's never seen it.
Suggest concrete improvements. Flag anything that will be painful to change
later once it's public.
```

## PR readiness

```
Is this branch ready to merge? Check: tests exist and pass, no debug/console
leftovers, no secrets, docs updated if behavior changed, and the diff does
only what the PR claims. List blockers, then nice-to-haves.
```

## Tip

Reviews auto-load nicely as [skills](../02-skills/skill-examples.md) and run cheaply as [headless CI passes](../04-claude-code-workflows/headless-automation.md) — a natural fit for routing to [GLM](../05-glm/).
