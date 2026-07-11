# Slash commands

Slash commands are **user-invoked** actions: you type `/name` to trigger a specific procedure on demand. They're the explicit counterpart to skills (which the model invokes automatically).

## Skill vs. slash command

- **Skill** — the *model* decides to load it when your request matches its description.
- **Slash command** — *you* decide, by typing `/command`.

In current Claude Code these have largely converged: a file in the commands location and a skill both surface as a slash command, and a skill with a good description can *also* be auto-invoked. Practical takeaway: write the procedure once; invoke it explicitly with `/name` when you want control, or let it auto-fire when the description matches.

## Defining one

Create a markdown file whose name becomes the command, with instructions in the body. Arguments passed after the command are available via a placeholder (commonly `$ARGUMENTS`):

```markdown
---
description: Scaffold a new API route with handler, service, and test.
---
Create a new route named $ARGUMENTS:
1. Add a thin handler in `src/routes/$ARGUMENTS.ts`.
2. Put logic in `src/services/$ARGUMENTS.ts`.
3. Write a Vitest test covering the happy path and one failure.
4. Run the tests.
```

Invoke with `/route users`.

## Dynamic context

Like skills, commands can inline live output before the model reads them:

```markdown
## Current status
!`git status --short`

## Instructions
Stage and commit the changes above with a Conventional Commit message.
```

## Built-ins worth knowing

Claude Code ships useful built-in commands (for example ones for simplifying, batching, debugging, looping). Run the help/list to see what's available in your version — they change over releases. `/model` (switch/inspect model) and `/reload` (rescan skills) are the ones you'll use constantly.

## When to reach for a command vs. a skill

- **Command** — a deliberate action you trigger at a known moment ("scaffold a route now").
- **Skill** — behavior you want applied automatically whenever a matching task comes up ("always follow test conventions").
