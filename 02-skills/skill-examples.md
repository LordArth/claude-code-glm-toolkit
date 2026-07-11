# Skill examples

Copy, adapt, ship. Each is a complete `SKILL.md`.

## 1. Conventional commits

```markdown
---
name: commit-message
description: >
  Use when the user asks for a commit message, wants to commit staged
  changes, or asks how to describe a change. Produces Conventional Commits.
---
## Current staged changes
!`git diff --cached`

## Instructions
Write a Conventional Commits message for the staged diff above.
- Format: `type(scope): summary` (max 72 chars), then a blank line, then why.
- Types: feat, fix, refactor, docs, test, chore, perf.
- Infer scope from the touched files. If the diff is empty, say so.
- Output only the message, no fences.
```

## 2. PR description

```markdown
---
name: pr-description
description: >
  Use when opening a pull request or asked to describe a branch's changes
  for review. Trigger on "PR", "pull request", "describe this branch".
---
## Commits on this branch
!`git log main..HEAD --oneline`

## Instructions
Write a PR description with: **What** (1–2 sentences), **Why**,
**How to test**, and **Risk** (what could break). Keep it scannable.
```

## 3. Security review pass

```markdown
---
name: security-review
description: >
  Use when asked to review code for security, check for vulnerabilities,
  or before merging auth/payment/input-handling changes.
---
# Security review
Review the target code for, in priority order:
1. Injection (SQL, command, template) and unsafe deserialization.
2. Broken authz — missing ownership/permission checks.
3. Secret handling — hardcoded keys, secrets in logs.
4. Unvalidated input crossing a trust boundary.

For each finding: file:line, severity (blocker/warn), and the minimal fix.
Ignore style. End with: safe-to-merge / fix-first.
```

## 4. Forked research agent (Claude Code)

```markdown
---
name: deep-research
description: Research a topic across the codebase thoroughly.
context: fork
agent: Explore
---
Research $ARGUMENTS thoroughly:
1. Find relevant files with Glob and Grep.
2. Read and analyze the code.
3. Summarize findings with specific file:line references.
```

`context: fork` runs this in an isolated agent so it doesn't pollute your main conversation; `agent: Explore` gives it read-only exploration tools.

## 5. House-style enforcer

```markdown
---
name: house-style
description: >
  Use when writing or editing any TypeScript in this repo. Trigger on
  new .ts/.tsx files or edits to existing ones.
---
# TS house style
- No `any`. Use `unknown` + narrowing.
- Prefer `type` aliases over `interface` unless extending.
- Named exports only; no default exports.
- Errors: throw typed error classes from `src/errors.ts`, never bare strings.
- Async: no floating promises; every await is handled.
```

Adapt the descriptions to the words *your* team uses — that's what makes them fire.
