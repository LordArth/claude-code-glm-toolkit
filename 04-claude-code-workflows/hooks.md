# Hooks

Hooks are **deterministic shell commands** that fire at lifecycle events in the agent's loop. They move enforcement out of the model's judgment and into the harness, so a rule holds every time regardless of what the model decides.

## Why deterministic matters

Asking the model "please run the linter after editing" works *usually*. A hook that runs the linter on every file edit works *always*. When you need a guarantee — formatting, secret-scanning, blocking edits to protected files — a hook is the right layer, not a prompt.

## Typical lifecycle events

- **Before a tool runs** — validate or block an action (e.g. refuse edits to `src/generated/`).
- **After a tool runs** — react to a result (e.g. run `prettier` after any file write).
- **On session start / prompt submit** — inject context or set up state.

Exact event names and config format evolve across releases; check the current hooks docs for the precise schema.

## Example: format on every edit

Conceptually, a hook that runs after a file-write tool:

```json
{
  "hooks": {
    "afterFileEdit": "prettier --write $FILE && eslint --fix $FILE"
  }
}
```

Now formatting is guaranteed, and it never spends model tokens or relies on the model remembering.

## Example: guard protected paths

A pre-tool hook that inspects the target path and exits non-zero to block the action if it touches a protected directory. The agent sees the block and routes around it.

## Hooks vs. skills vs. CLAUDE.md

- **`CLAUDE.md` / skills** — *guidance*. The model reads them and usually complies.
- **Hooks** — *enforcement*. The harness executes them; compliance isn't optional.

Use guidance for judgment-based behavior; use hooks for invariants you cannot allow the model to skip. A good setup uses both: a skill explains the release process, a hook blocks a release if tests didn't pass.

## Keep hooks fast and safe

They run inline in the loop, so a slow hook slows every relevant action. Make them quick, idempotent, and careful — a buggy hook can wedge the agent. Log their output while developing.
