# CLAUDE.md configuration

`CLAUDE.md` is a file at your project root that Claude Code loads into **every** session. It's the agent's standing knowledge of your project — conventions, commands, and the traps a newcomer always hits.

## What to put in it

- **Commands:** how to install, run, test, lint, build. Exact invocations.
- **Stack & conventions:** language, framework, package manager, code style.
- **Architecture in brief:** the 3–5 things about layout that aren't obvious.
- **House rules:** "always add a test", "never edit generated files", "commit style".
- **Known traps:** the mistakes people (and agents) repeatedly make here.

## What *not* to put in it

- **Task-specific procedures.** A multi-step release checklist belongs in a [skill](../02-skills/), loaded on demand — not paid for on every turn.
- **Giant reference dumps.** Same reason: `CLAUDE.md` is always-on context. Keep it lean.

## The always-on cost

Everything in `CLAUDE.md` is in context on every single interaction. That's its value (guaranteed presence) and its cost (constant token spend, and dilution if it's bloated). A tight 40-line `CLAUDE.md` outperforms a rambling 400-line one. When a fact in it grows into a *procedure*, move it to a skill.

## Example skeleton

```markdown
# Project: acme-api

## Commands
- Install: `pnpm install`
- Dev: `pnpm dev`
- Test: `pnpm test` (Vitest)
- Lint: `pnpm lint` (must pass before commit)

## Conventions
- TypeScript strict. No `any`.
- Named exports only.
- Errors: throw typed classes from `src/errors.ts`.

## Architecture
- `src/routes/` — HTTP handlers, thin.
- `src/services/` — business logic, testable, no HTTP.
- `src/db/` — queries only; no logic.

## Traps
- Migrations are NOT auto-run. Run `pnpm migrate` after pulling.
- `src/generated/` is codegen — never hand-edit.
```

## Scope

You can also keep a personal, git-ignored layer for your own preferences without imposing them on the team. Commit the shared `CLAUDE.md`; keep personal overrides local.
