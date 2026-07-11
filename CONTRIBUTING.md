# Contributing

Thanks for helping keep this current — the Claude Code and GLM ecosystems move fast, and half the value of this repo is that it doesn't rot.

## Good contributions

- **Fixes**: a config that drifted, a renamed model, a broken command, a dead link.
- **Recipes**: a repeatable workflow you use in real work (see [`06-recipes/`](06-recipes/) for the format).
- **Prompts**: additions to the [prompt library](07-prompt-library/) that you've actually tested.
- **Clarity**: tightening prose, better examples, removing fluff.

## Principles

1. **Dense over long.** Every paragraph earns its place. Cut anything that reads like filler.
2. **Model-portable by default.** Prefer techniques that work on both Claude and GLM. If something is engine-specific, label it.
3. **Show, don't assert.** A concrete example beats a paragraph of adjectives.
4. **Date volatile facts.** Prices, model names, and defaults change. If you cite one, note roughly when it was true.
5. **No secrets.** Never commit API keys. Use placeholders like `your_zai_api_key`.

## How to submit

1. Fork, branch, edit.
2. Keep each file focused on one idea; if a file grows past ~250 lines, consider splitting.
3. Open a PR with a one-line summary of what changed and why.

## Style

- Markdown, sentence-case headings.
- Fenced code blocks with a language tag.
- Relative links between docs so they work on any fork.
