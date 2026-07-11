# Multi-model delegation

The point of running Claude Code on a swappable engine isn't to pick a winner — it's to **route**. GLM for volume, Claude for sustained judgment. Here's how to make switching a one-command habit.

## The routing principle

By the vendors' own published numbers:

- **GLM-5.2** — near-frontier on single-shot and short-loop coding, at ~2–5% of frontier cost. Great for volume.
- **Top Claude models** — better on long-horizon, whole-repo autonomy where judgment compounds over many steps.

So: **route by task shape, not by loyalty.**

## A routing table

| Task | Engine | Why |
|---|---|---|
| Boilerplate, scaffolding, codegen | GLM | High volume, low judgment |
| Test writing, small refactors | GLM | Short-loop, verifiable |
| Bulk review passes, triage, summaries | GLM | Volume; cost scales |
| Routine bug fixes with a clear repro | GLM | Contained |
| Whole-repo refactor across many files | Claude | Sustained judgment |
| Architecture decisions, tricky design | Claude | Long-horizon reasoning |
| Gnarly bug with no clear repro | Claude | Deep multi-step debugging |
| Anything you'll ship unreviewed | Claude | Higher reliability ceiling |

Treat it as a default, not dogma — your mileage varies by domain, and the models keep moving.

## Make switching one command

A shell function that launches Claude Code against GLM, leaving your default (`claude`) on Anthropic:

```bash
# ~/.zshrc
glm() {
  ANTHROPIC_BASE_URL="https://api.z.ai/api/anthropic" \
  ANTHROPIC_AUTH_TOKEN="$ZAI_API_KEY" \
  API_TIMEOUT_MS="3000000" \
  ANTHROPIC_DEFAULT_OPUS_MODEL="glm-5.2" \
  ANTHROPIC_DEFAULT_SONNET_MODEL="glm-5.2" \
  ANTHROPIC_DEFAULT_HAIKU_MODEL="glm-4.7" \
  claude "$@"
}
```

Now `claude` = Anthropic, `glm` = GLM. Same repo, same skills, pick per task. (Keep `ZAI_API_KEY` in your environment or a secret manager, not hardcoded.)

## Delegating within a single session

You can also mix at a finer grain: use the cheap engine for a session's grunt work, and when you hit something that needs judgment, `/model` up (or drop into a `claude` session) for that step. The skills and `CLAUDE.md` carry over because they live in the repo, not the engine.

## Verify the engine before long runs

Before burning a long agentic session, confirm the backend: run `/model`, or ask "what model are you?". A mis-set env var silently falling back to the wrong engine (or the wrong *cost*) is the classic footgun. See [troubleshooting](../05-glm/troubleshooting.md).

## The honest bottom line

Routing gets you most of the cost savings with little of the quality loss — *if* you keep a verification loop (tests, review) as the exit criterion. No engine, cheap or frontier, replaces that.
