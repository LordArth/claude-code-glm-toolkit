# Troubleshooting GLM + Claude Code

The setup is two env vars, and yet most failures come from the same short list. Work down it.

## "It's still using a Claude model / hitting Anthropic"

Your env didn't load or is wrong.

1. **Open a NEW terminal.** Env vars load at launch; an already-open session never sees your edits. This is the #1 cause.
2. **Check the base URL:** `echo $ANTHROPIC_BASE_URL` should print `https://api.z.ai/api/anthropic`. If empty, re-export or fix `settings.json`.
3. **Confirm in-session:** run `/model`. It should show a GLM model, not `claude-...`.
4. **Ask it:** "what model are you?" — it should self-identify as GLM. If it says Claude, routing is wrong.

## "Invalid API key" / auth failures

- You used **`ANTHROPIC_API_KEY`** instead of **`ANTHROPIC_AUTH_TOKEN`**. Claude Code validates `ANTHROPIC_API_KEY` against Anthropic, which rejects a Z.ai key. Use `ANTHROPIC_AUTH_TOKEN`.
- Wrong key for the endpoint: a Z.ai key won't work on OpenRouter and vice-versa. Match key to base URL.
- On first launch you must answer **Yes** to "Do you want to use this API key?".

## "Wrong endpoint path"

Using the generic `https://api.z.ai/api/coding/paas/v4` (OpenAI-style) with Claude Code fails. Claude Code needs the **Anthropic-compatible** path: `https://api.z.ai/api/anthropic`. The `paas/v4` path is for OpenAI-style tools (Cursor, etc.).

## "1M context isn't working"

You omitted the bracket suffix. Use `glm-5.2[1m]`, not `glm-5.2`, in the relevant model slot.

## Timeouts on big tasks

GLM/open-weight hosts can be slower on large jobs. Set `"API_TIMEOUT_MS": "3000000"`. If timeouts persist, check the provider's status page — hosted GLM uptime can be spotty; keep a fallback (GLM-4.7 or a Claude session) for deadline days.

## Statusline / usage data looks wrong

Some GLM endpoints don't return usage stats in Anthropic's exact format, so context/usage indicators may misreport. Cosmetic — it doesn't affect the actual work.

## Sub-agents with heavy reasoning regress

On some prompts (extended-thinking sub-agents), a cheaper engine can underperform. Route those specific steps back to a frontier Claude session. This is [multi-model delegation](../04-claude-code-workflows/multi-model-delegation.md) working as intended.

## Still stuck?

Re-read the [setup guide](../00-getting-started/running-glm-with-claude-code.md) line by line, and diff your `settings.json` against it. Nine times out of ten it's the terminal-restart or the `AUTH_TOKEN` vs `API_KEY` issue.
