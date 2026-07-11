# Writing SKILL.md

Every skill needs a `SKILL.md` with two parts: **YAML frontmatter** (discovery metadata) and a **Markdown body** (the actual instructions).

## The frontmatter

```yaml
---
name: test-writer
description: >
  Use when writing or expanding tests. Covers Vitest and Playwright,
  and house style (integration over unit, no DB mocks). Trigger when
  the user asks for tests, coverage, or mentions a failing test.
---
```

- **`name`** — the skill's identifier (often mirrors the folder name).
- **`description`** — the trigger. This is the most important line in the whole file. See [skill descriptions](skill-descriptions.md).

## The body

Plain Markdown. Write it like an onboarding doc — imperative, concrete, scoped.

```markdown
# Test writing conventions

When asked for tests, follow these rules.

## Framework
- Vitest for unit and integration.
- Playwright for end-to-end.
- Never introduce Jest — it's not configured here.

## Style
- Prefer integration tests over heavily-mocked unit tests.
- Do not mock the database; use the test container.
- One assertion theme per test; name tests as behavior statements.

## Procedure
1. Read the module under test and its existing tests.
2. Write tests for the happy path and the two most likely failure modes.
3. Run the suite and fix until green.
```

## Referencing bundled files

Point at supporting files by relative path; they load only when needed:

```markdown
For the full matrix of edge cases, read `edge-cases.md`.
Run `scripts/gen-fixtures.py` to regenerate test fixtures.
```

## Dynamic context injection (Claude Code)

You can inline live command output into the skill before the model reads it:

```markdown
## Current changes
!`git diff HEAD`

## Instructions
Summarize the diff above and flag risky changes.
```

Claude Code runs the `!`...`` command and substitutes its output, so the skill arrives already grounded in your real working tree.

## Keep the body tight

Long reference material is cheap *only because it's separate*. Keep `SKILL.md` itself focused; push bulky detail into referenced files.
