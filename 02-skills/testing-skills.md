# Testing skills

A skill that doesn't fire is worthless, and one that fires too often is a nuisance. Test both the trigger and the behavior.

## Start from a gap, not a guess

Anthropic's own advice: **start with evaluation.** Run the agent on representative tasks *without* the skill and note where it struggles or needs hand-holding. Build the skill to close that specific gap, then confirm it did.

## Test the trigger

1. **Positive phrasings.** Write down 5 different ways a user might ask for this. Send each; confirm the skill loads every time. If one misses, widen the `description`.
2. **Negative cases.** Send 2–3 unrelated requests. Confirm the skill does *not* load. If it fires spuriously, tighten the description or add an anti-trigger.

You can usually tell a skill loaded because the agent's behavior visibly follows its instructions; some harnesses also surface which skills were used.

## Test the behavior

- Run the skill's intended task and check the output matches the spec in the body.
- Try the **edge case** you were worried about. If the skill doesn't handle it, add an example or an explicit rule.
- Confirm any bundled scripts actually run in the target environment.

## Iterate on the file, not the prompt

When it misbehaves, fix the `SKILL.md`:
- Wrong trigger → edit `description`.
- Wrong output → tighten instructions or add a worked example.
- Too long / slow → move detail into referenced files (progressive disclosure).

## Keep skills honest over time

Tools evolve. A skill that references a renamed command or a dropped dependency will quietly misfire. Treat skills like code: review them when the project changes, and keep project skills in the repo so they travel and get updated with everything else.

## Cross-agent check

Because `SKILL.md` is an open standard, verify important skills work on each agent you use (Claude Code on Claude *and* on GLM, for instance). Behavior is largely portable, but trigger sensitivity and instruction-following can differ slightly between engines — a well-specified skill minimizes the gap.
