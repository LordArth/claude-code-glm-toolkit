# Your first session

A 10-minute tour to build intuition for the loop.

## 1. Start in a real repo

```bash
cd some-project
claude
```

Don't start in an empty folder — the tool shines when it has code to read.

## 2. Ask it to orient itself

```
Explore this codebase and give me a 5-bullet map: what it does, the main
entry points, the key modules, the test setup, and anything that looks risky
or unusual. Don't change anything.
```

Watch how it uses read-only tools to build understanding before acting. This "explore first, then act" instinct is worth reinforcing in your own prompts.

## 3. Give it a small, verifiable task

```
Add input validation to the `createUser` function so empty emails are
rejected with a clear error. Add a test that proves it. Run the tests.
```

Notice it edits, then runs the tests, then reports. The **verification loop** is what makes agent output trustworthy — always give it a way to check its own work.

## 4. Create a `CLAUDE.md`

```
Create a CLAUDE.md capturing this project's conventions: package manager,
test command, code style, and the two or three things a new contributor
always gets wrong.
```

Now every future session starts with that context for free. ([deep dive](../04-claude-code-workflows/claude-md-config.md))

## 5. Turn a repeated instruction into a skill

If you find yourself explaining the same procedure twice, stop and make a [skill](../02-skills/). Example: a `test-writer` skill that encodes your framework choices and house style so you never re-explain them.

## Habits that pay off immediately

- **Scope tightly.** "Fix the auth bug in `login.ts`" beats "fix auth."
- **Demand verification.** Ask for tests or a runnable check, not just a claim.
- **Keep context clean.** Long meandering sessions degrade; start fresh for new tasks. ([context management](../04-claude-code-workflows/context-management.md))
- **Read the diffs.** You're the reviewer. The agent is fast, not infallible.

Next: sharpen the words themselves in [Prompt Engineering →](../01-prompt-engineering/).
