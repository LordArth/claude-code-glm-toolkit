# Recipe: Documentation

**Goal:** docs that are accurate now and stay accurate — README, API docs, inline comments, ADRs.

**Engine:** GLM is fine for most doc generation (short-loop, verifiable against code).

## Generate from the code, grounded

```
Read <module> and write API documentation for its public interface.
For each exported function: signature, what it does, params (with types
and constraints), return value, thrown errors, and one short example.
Base everything on the actual code — do not invent parameters or behavior.
```

"Base everything on the actual code" is the anti-hallucination clause. Keep it.

## README from scratch

```
Write a README for this project: one-line description, features, install,
quickstart (copy-pasteable), configuration, and a project-structure map.
Pull commands from package.json / the build config, not assumptions.
Verify each command exists before including it.
```

## Keep docs from rotting

- A [skill](../02-skills/) that flags when code changed but its docs didn't.
- A [headless check](../04-claude-code-workflows/headless-automation.md) in CI: "does this diff change public behavior without updating docs? List gaps."

## Inline comments — sparingly

```
Add comments ONLY where the code is non-obvious: explain WHY, not WHAT.
Don't comment self-evident lines. Don't restate the function name.
```

The default failure mode is over-commenting. Constrain it to the *why*.

## Gotchas

- **Verify commands and signatures against the source.** Generated docs confidently describe things that don't exist if you don't ground them.
- **Match the existing voice** if there is one — paste a sample and say "match this tone."
- **Docs are code.** Review them, version them, and keep them in the repo so they travel and update with everything else.
