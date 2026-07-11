# GLM models

The GLM family, focused on what matters for coding agents. (Mid-2026 snapshot — confirm current names in the Z.ai docs.)

## The lineup

| Model | Role | Use it for |
|---|---|---|
| **GLM-5.2** | Flagship coding model | Your main engine: features, refactors, tests, most coding work |
| **GLM-4.7** | Fast workhorse | The "Haiku slot": routine edits, high-volume simple tasks, cheap-and-fast |
| **GLM-4.5-Air** | Older lightweight tier | Superseded by 4.7 as the default fast model |

## GLM-5.2 highlights

- Announced **June 2026**, with **MIT-licensed open weights** — you can self-host if you have the hardware.
- **Near-frontier** on many single-shot and short-loop coding benchmarks, by vendor-published numbers.
- Supports an extended **1M-token context** via the `glm-5.2[1m]` identifier (the bracket suffix is required — omitting it is a top setup mistake).

## Mapping models to Claude Code slots

Claude Code has three internal tiers (Opus/Sonnet/Haiku). Map them to GLM:

```json
"ANTHROPIC_DEFAULT_OPUS_MODEL":   "glm-5.2",
"ANTHROPIC_DEFAULT_SONNET_MODEL": "glm-5.2",
"ANTHROPIC_DEFAULT_HAIKU_MODEL":  "glm-4.7"
```

Put the flagship in the Opus/Sonnet slots (the model does your real work) and the cheaper, faster model in the Haiku slot (quick internal calls). For big inputs, set the Sonnet/Opus slot to `glm-5.2[1m]`.

## Self-hosting the open weights

MIT weights mean you *can* run GLM-5.2 yourself — but realistically it needs serious hardware (cluster-class RAM/VRAM, or heavy quantization), not a laptop. For nearly everyone, hosted access via Z.ai, OpenRouter, or Baseten is the practical path. See [GLM API](glm-api.md).

## Peak-hour pricing wrinkle

GLM usage can cost more during peak hours (multipliers apply in certain windows) and less off-peak, with promotional off-peak rates at times. If you run heavy automated jobs, schedule them for off-peak windows. See [cost optimization](cost-optimization.md).
