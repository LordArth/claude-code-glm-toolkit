# Subagents

A subagent is a **separate agent with its own context window** that the main agent delegates a scoped task to. It does the work, then returns a summary — the noisy intermediate steps never touch your main conversation.

## Why isolation matters

Context is a finite, degrading resource. A big sub-task — "explore 40 files and find where auth is enforced" — generates a lot of intermediate reading. Do it inline and your main context fills with noise; do it in a subagent and you get back just the answer. Isolation keeps the main loop sharp.

## Skill vs. subagent

- A **[skill](../02-skills/)** modifies how the *main* agent behaves (guidance).
- A **subagent** is a *separate worker* the main agent hands a task to (delegation).

Use a skill to change behavior in place; use a subagent to run a scoped task in its own context and get a summary back.

## Common patterns

**Explore / research.** Delegate codebase exploration to a read-only agent optimized for it. It reads widely and returns findings with file references, without spending your main context on every file.

**Plan then execute.** One agent produces a plan in a clean context; the main agent executes it. Keeps planning uncontaminated by implementation detail.

**Parallel fan-out.** Split independent sub-tasks across subagents to work in parallel, then merge results.

**Focused specialists.** A `code-reviewer` subagent with a tight system prompt and only the tools review needs.

## Skills + subagents together

A skill can *run inside* a forked subagent. In Claude Code, `context: fork` in a skill's frontmatter plus an `agent:` type runs the skill's body as the task in an isolated agent:

```markdown
---
name: deep-research
description: Research a topic across the codebase.
context: fork
agent: Explore
---
Research $ARGUMENTS: find relevant files, read them, summarize with file refs.
```

Built-in exploration agents deliberately skip heavy context (like `CLAUDE.md` and git status) to stay lean and fast.

## When *not* to use one

- Tiny tasks — the delegation overhead isn't worth it.
- Work that needs your full conversation context to make sense (subagents start fresh).
