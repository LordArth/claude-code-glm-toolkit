# GLM API

How to reach GLM, and the exact knobs that matter for Claude Code.

## The endpoints

| Path | Base URL | For |
|---|---|---|
| **Z.ai (Anthropic-compatible)** | `https://api.z.ai/api/anthropic` | Claude Code and other Anthropic-protocol harnesses. USD billing, overseas access. |
| **BigModel (Anthropic-compatible)** | `https://open.bigmodel.cn/api/anthropic` | Mainland China / CNY billing. Same protocol. |
| **Z.ai OpenAI-compatible** | `https://api.z.ai/api/coding/paas/v4` | Editors that expect an OpenAI-style endpoint (Cursor, Windsurf, Continue). |
| **OpenRouter** | `https://openrouter.ai/api/v1` | Aggregator: failover, one key for many models. |
| **Baseten** | `https://inference.baseten.co` | Dedicated hosting of the open weights. |

**Critical:** for Claude Code you want the **Anthropic-compatible** path (`/api/anthropic`), not the generic `paas/v4` one. Using the wrong path is a top failure mode.

## Auth

- Set **`ANTHROPIC_AUTH_TOKEN`** to your Z.ai key. **Do not** use `ANTHROPIC_API_KEY` — Claude Code will try to validate that against Anthropic and fail.
- On OpenRouter, follow their key convention (their docs specify which env var).

## Timeouts

GLM (and open-weight hosts) can be slower than Anthropic's endpoint on big tasks. Set a generous timeout:

```json
"API_TIMEOUT_MS": "3000000"
```

## Model identifiers

- `glm-5.2` — flagship.
- `glm-5.2[1m]` — flagship with 1M context (brackets required).
- `glm-4.7` — fast workhorse.

Identifiers are case-sensitive and provider-specific. On OpenRouter, copy the exact model ID from their model library — it may be namespaced (e.g. a `zhipu/`-style prefix).

## OpenAI-compatible use (non-Claude-Code)

For Cursor/Windsurf/Continue, add a custom provider with the `paas/v4` base URL, your Coding Plan key, and the model name (`GLM-5.2`). Those tools treat it like any OpenAI-compatible endpoint — no Anthropic URL involved.

## Included capabilities

Z.ai's Coding Plan tiers commonly include extras like vision, web search, and a docs reader. Enable them in your harness where supported for mockup-to-code and live doc lookup. Check your plan for specifics.
