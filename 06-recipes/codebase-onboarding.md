# Recipe: Codebase onboarding

**Goal:** understand an unfamiliar repo fast, and leave behind a `CLAUDE.md` so every future session starts informed.

**Engine:** GLM is fine for the mapping; use Claude for deep architectural judgment on a large/gnarly codebase.

## Step 1 — Map it (read-only)

```
Explore this repository without changing anything. Give me:
1. What it does, in two sentences.
2. The main entry points and how a request/data flows through.
3. The 5 most important modules and each one's job.
4. How to install, run, and test it (exact commands).
5. Anything surprising, risky, or non-standard.
Cite specific files.
```

Delegate this to an [Explore subagent](../04-claude-code-workflows/subagents.md) so it doesn't flood your main context.

## Step 2 — Probe the risky parts

```
Focus on <the module from step 1 that looked riskiest>. Explain how it
works, what could break it, and what a new contributor most often gets
wrong here.
```

## Step 3 — Capture it

```
Create a CLAUDE.md capturing what you learned: commands, conventions,
architecture in 5 bullets, and the top 3 traps. Keep it under 50 lines.
```

Commit that `CLAUDE.md`. You just paid the onboarding cost once for every future session and teammate. ([why](../04-claude-code-workflows/claude-md-config.md))

## Gotchas

- Ask for **file citations** — ungrounded summaries drift.
- Don't let it start editing during exploration; say "read-only" explicitly.
- For giant repos, map top-down (structure first), then drill into one area at a time to keep context focused.
