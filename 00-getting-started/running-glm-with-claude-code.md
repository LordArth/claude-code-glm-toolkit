# Running GLM with Claude Code

This is the headline workflow: keep the Claude Code experience you like, swap the engine for GLM, and cut per-token cost to roughly **2–5%** of frontier pricing. Same CLI, same skills, same muscle memory.

## How the redirect works

Claude Code reads a few environment variables at launch to decide where to send requests. Z.ai exposes an **Anthropic-compatible** endpoint, so pointing Claude Code at it "just works":

```
Claude Code  ──►  https://api.z.ai/api/anthropic  ──►  GLM models
```

Two variables do the heavy lifting:

- `ANTHROPIC_BASE_URL` → the Z.ai Anthropic-compatible endpoint.
- `ANTHROPIC_AUTH_TOKEN` → your Z.ai key. **Not** `ANTHROPIC_API_KEY`.

## Method 1 — settings.json (recommended)

Edit `~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.z.ai/api/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "your_zai_api_key",
    "API_TIMEOUT_MS": "3000000",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "glm-5.2",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "glm-5.2",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "glm-4.7"
  }
}
```

The three `ANTHROPIC_DEFAULT_*_MODEL` slots map Claude Code's internal model tiers onto GLM models. Put the flagship in the Opus/Sonnet slots and a cheaper model in the Haiku slot.

## Method 2 — shell env vars

```bash
export ANTHROPIC_BASE_URL="https://api.z.ai/api/anthropic"
export ANTHROPIC_AUTH_TOKEN="your_zai_api_key"
export API_TIMEOUT_MS="3000000"
```

Add these to `~/.zshrc` or `~/.bashrc` to persist. (Windows: `setx ANTHROPIC_AUTH_TOKEN your_zai_api_key` and `setx ANTHROPIC_BASE_URL https://api.z.ai/api/anthropic`.)

## Method 3 — the wizard

Z.ai ships a helper that configures tools for you:

```bash
npx @z_ai/coding-helper
```

Good for a first setup; the manual method above is better once you want control and repeatability.

## Launch

```bash
# MUST be a new terminal — env vars load at launch
claude
```

When prompted *"Do you want to use this API key?"* → **Yes**. Inside the session, run `/model` and confirm it shows a GLM model. As a belt-and-suspenders check, ask it *"what model are you?"* — it should self-identify as GLM.

## The 1M-context trick

GLM-5.2 supports an extended 1M-token context, but you have to ask for it by name using the bracketed identifier:

```json
"ANTHROPIC_DEFAULT_SONNET_MODEL": "glm-5.2[1m]"
```

The `[1m]` suffix is easy to miss and is one of the most common setup mistakes when people want the big context window.

## Alternatives to the direct Z.ai endpoint

| Path | Base URL | When |
|---|---|---|
| **Z.ai direct** | `https://api.z.ai/api/anthropic` | Default; USD billing, overseas access |
| **BigModel** | `https://open.bigmodel.cn/api/anthropic` | Mainland China / CNY billing |
| **OpenRouter** | `https://openrouter.ai/api/v1` | Aggregator, failover, one key for many models |
| **Baseten** | `https://inference.baseten.co` | Dedicated hosting of open weights |

See [GLM API](../05-glm/glm-api.md) for the details and [troubleshooting](../05-glm/troubleshooting.md) when something misbehaves.

## Cost & routing reality check

GLM is excellent for volume and short-loop coding, and meaningfully behind top Claude models on long-horizon autonomy. Don't marry one engine — **route**. The [multi-model delegation guide](../04-claude-code-workflows/multi-model-delegation.md) gives you a shell function and a task table so switching is one command.
