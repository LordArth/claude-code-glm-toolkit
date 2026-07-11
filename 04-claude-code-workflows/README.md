# 04 · Claude Code Workflows

This is where the harness earns its keep. The features here change agent behavior far more than prompt wording does — and they all work identically whether the engine is Claude or [GLM](../00-getting-started/running-glm-with-claude-code.md).

Read in order:

1. [CLAUDE.md config](claude-md-config.md) — always-on project context.
2. [Slash commands](slash-commands.md) — explicit, user-invoked actions.
3. [Subagents](subagents.md) — isolated context for delegated work.
4. [Hooks](hooks.md) — deterministic automation at lifecycle events.
5. [Headless automation](headless-automation.md) — Claude Code in scripts and CI.
6. [Context management](context-management.md) — keeping the loop sharp.
7. [Multi-model delegation](multi-model-delegation.md) — routing between Claude and GLM.

**The layered model:** `CLAUDE.md` is always loaded (rules for all work). Skills load on demand (task-specific expertise). Hooks fire deterministically (enforcement). Subagents isolate context (delegation). Learn which layer a given need belongs to and the whole system gets simpler.
