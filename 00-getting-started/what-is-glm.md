# What is GLM?

GLM is a family of large language models from **Zhipu AI / Z.ai** (a Beijing lab building LLMs since 2019). The coding-focused GLM models have become a popular backend for agentic coding tools because they hit near-frontier quality on many short-loop coding tasks at a small fraction of the cost of top-tier proprietary models.

## The lineup (mid-2026 snapshot)

| Model | Role | Notes |
|---|---|---|
| **GLM-5.2** | Flagship coding model | Announced June 2026; MIT-licensed open weights. Near-frontier on single-shot / short-loop coding. |
| **GLM-4.7** | Fast / routine workhorse | Cheaper; good default for the "Haiku slot" and high-volume routine edits. |
| **GLM-4.5-Air** | Older lightweight tier | Superseded as the default fast model by 4.7. |

> Model names and defaults change fast. Always confirm against the live Z.ai docs before trusting a config snippet more than a few weeks old.

## Why it matters for this repo

Because GLM speaks the Anthropic-compatible protocol via Z.ai's endpoint, you can drop it under Claude Code and keep every skill, hook, and workflow you already have. The honest trade-off, by the vendor's own published numbers:

- **GLM-5.2 is strong** on single-shot and short-loop coding, at ~2–5% of frontier per-token cost.
- **It trails top Claude models** on long-horizon, whole-repo autonomy where sustained judgment compounds.

The winning move isn't picking a side — it's **routing**. See [GLM vs Claude](../05-glm/glm-vs-claude.md) and [multi-model delegation](../04-claude-code-workflows/multi-model-delegation.md).

## Open weights

GLM-5.2 ships MIT-licensed weights, so you can also self-host (with serious hardware — think cluster or heavy quantization, not a laptop). For most people, the hosted Z.ai endpoint or an aggregator like OpenRouter/Baseten is the practical path. See [GLM API](../05-glm/glm-api.md).
