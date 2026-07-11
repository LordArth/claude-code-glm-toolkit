# 03 · Tools & MCP

Tools are how a model *acts* on the world instead of just talking about it. **Tool use** (a.k.a. function calling) lets the model call functions you define. **MCP** (Model Context Protocol) is the open standard for exposing tools and data over a server so any compatible agent can use them.

Read in order:

1. [Tool use basics](tool-use-basics.md) — the request/response loop.
2. [Tool definitions](tool-definitions.md) — writing schemas the model uses correctly.
3. [MCP overview](mcp-overview.md) — what it is and why it matters.
4. [Building MCP servers](building-mcp-servers.md) — a minimal server, end to end.
5. [MCP server catalog](mcp-server-catalog.md) — useful servers to plug in.
6. [Tool design patterns](tool-design-patterns.md) — making tools the model uses well.

**Skill vs. tool vs. subagent, in one line each:** a [skill](../02-skills/) changes how the agent behaves; a **tool/MCP** gives it new things it can *do*; a [subagent](../04-claude-code-workflows/subagents.md) is a separate worker it delegates to. They compose.
