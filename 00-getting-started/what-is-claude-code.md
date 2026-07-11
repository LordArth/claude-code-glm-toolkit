# What is Claude Code?

Claude Code is Anthropic's agentic coding tool. You run it from the terminal (also desktop, IDE extensions, and web), point it at a project, and give it goals in natural language. It reads files, runs commands, edits code, executes tests, and iterates — an autonomous loop, not a single request/response.

## Why "harness" is the right word

A chatbox takes text and returns text. Claude Code takes a goal and runs a **loop**: think → act (read a file, run a command, edit code) → observe the result → repeat until done. That loop is where the leverage is. The exact wording of your prompt matters far less than the structure you give the loop:

- **`CLAUDE.md`** — always-loaded project context and rules. ([guide](../04-claude-code-workflows/claude-md-config.md))
- **Skills** — on-demand expertise that loads only when relevant. ([guide](../02-skills/))
- **Subagents** — isolated context windows for delegated sub-tasks. ([guide](../04-claude-code-workflows/subagents.md))
- **Hooks** — deterministic shell commands fired at lifecycle events. ([guide](../04-claude-code-workflows/hooks.md))
- **MCP** — connections to external tools and data. ([guide](../03-tools-and-mcp/))

## The key architectural fact

Claude Code communicates with its model over the **Anthropic Messages protocol**. It reads a handful of environment variables at launch — chiefly `ANTHROPIC_BASE_URL` and an auth token — to decide *where* to send requests. Point those at a compatible endpoint and the entire harness runs on a different model with zero code changes.

That is the whole basis for [running GLM inside Claude Code](running-glm-with-claude-code.md).

## What it is not

- Not just autocomplete. It plans and executes multi-step work.
- Not locked to Anthropic's models (see above).
- Not magic — it still needs a verification loop (tests, CI) to be trustworthy on anything important.
