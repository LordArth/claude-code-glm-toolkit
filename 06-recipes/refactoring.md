# Recipe: Refactoring

**Goal:** change structure without changing behavior — safely and incrementally.

**Engine:** small, contained refactors → GLM. Large cross-cutting refactors that touch many files and need consistent judgment → Claude.

## The golden rule

**Tests first.** Never refactor code you can't verify. If coverage is thin, generate a characterization test that pins current behavior *before* touching anything:

```
Before refactoring, write tests that capture the CURRENT behavior of
<target> (including any quirks). Run them — they must pass against the
existing code. These are my safety net.
```

## The refactor prompt

```
Refactor <target> to <specific goal: extract this, remove that duplication,
introduce this pattern>. Constraints:
- Behavior must not change; the safety-net tests must still pass.
- One logical change at a time; show me the plan before editing.
- Run the tests after each step.
```

Ask for the **plan first** on anything non-trivial, approve it, then let it execute. This catches wrong directions before they cost edits.

## Incremental beats big-bang

Large refactors fail when done in one giant leap. Break it into steps that each keep the tests green. This is exactly where a frontier model's sustained judgment helps — it can hold the whole shape in mind across steps.

## Gotchas

- **"Behavior must not change" is the load-bearing instruction.** State it explicitly, every time.
- **Watch for scope creep** — the agent "improving" things you didn't ask about. Constrain it: "only the change I described."
- **Review the diff, always.** You own correctness. Fast is not the same as right.
