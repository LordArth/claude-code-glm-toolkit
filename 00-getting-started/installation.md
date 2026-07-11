# Installation

## Prerequisites

- **Node.js** (LTS). Claude Code is distributed via npm.
- A terminal you're comfortable in (macOS/Linux native; Windows works, WSL optional).
- An API key — either an **Anthropic** key (for Claude models) or a **Z.ai** key (for GLM). You can switch anytime.

## Install the CLI

```bash
npm install -g @anthropic-ai/claude-code
```

Platform-native installers also exist (check the official docs for the current one-liners):

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash

# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex
```

Verify:

```bash
claude --version
```

## First launch

```bash
cd your-project
claude
```

On first run it walks you through auth. If you're using Anthropic's models, log in or paste your key. If you're using GLM, set up the env first — see **[Running GLM with Claude Code](running-glm-with-claude-code.md)** — then launch.

## Where config lives

- `~/.claude/settings.json` — global settings and env (this is where GLM routing goes).
- `.claude/settings.json` — per-project settings, committed with the repo.
- `.claude/settings.local.json` — per-project, **git-ignored** (personal overrides, keys).
- `CLAUDE.md` — project context, loaded every session. ([guide](../04-claude-code-workflows/claude-md-config.md))
- `.claude/skills/` — project skills. `~/.claude/skills/` — personal skills. ([guide](../02-skills/))

## Sanity check

Inside a session, type `/model` to confirm which model is active. If you configured GLM and it still shows a Claude model, your env didn't load — open a **new** terminal and retry.
