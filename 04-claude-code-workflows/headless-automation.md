# Headless automation

Claude Code isn't only interactive. You can run it non-interactively — in scripts, cron jobs, and CI — to automate repetitive agent work.

## The print / headless mode

Run a single prompt and get the result to stdout, no REPL:

```bash
claude -p "Summarize the changes in the last 10 commits as release notes."
```

`-p` (print) runs one turn and exits. Pipe input in, capture output — it composes with normal shell tooling:

```bash
git diff main | claude -p "Review this diff. List blockers only. Exit 0 if none."
```

## CI use cases

- **Automated PR review** — run a review prompt against the diff, post the result as a comment.
- **Changelog / release notes** — generate from commit history on tag.
- **Docs drift check** — flag when code changed but docs didn't.
- **Triage** — summarize and label incoming issues.

## Patterns that hold up

1. **Scope tightly and give a verification path.** Headless runs have no human in the loop, so the prompt must be self-checking (tests, exit codes, explicit criteria).
2. **Make output machine-readable when a script consumes it.** Ask for JSON or a clear exit-code convention. See [output control](../01-prompt-engineering/output-control.md).
3. **Pin the model.** In CI, be explicit about which model/engine runs so results are reproducible.
4. **Budget and time-box.** Set timeouts; agent loops can run long. `API_TIMEOUT_MS` matters, especially on slower backends.

## GLM in automation

Headless automation is exactly where routing to [GLM](../00-getting-started/running-glm-with-claude-code.md) pays off most: high-volume, short-loop, well-verified tasks (review passes, summaries, triage) are GLM's strength, and cost scales with volume. Reserve frontier Claude for the CI steps that need sustained judgment. Set the backend via the same env vars — CI just exports them before invoking `claude -p`.

## Guardrails

Non-interactive means no one to catch a bad action. Run in a constrained environment, scope credentials, prefer read-only tools, and require tests to gate anything that writes.
