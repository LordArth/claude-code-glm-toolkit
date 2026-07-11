# MCP overview

MCP (Model Context Protocol) is an open standard for connecting AI agents to external tools and data. Instead of hard-wiring integrations into each app, you run an **MCP server** that exposes tools/resources, and any **MCP client** (Claude Code, Claude Desktop, and other compatible agents) can use them.

## The mental model

```
   Agent (MCP client)  ◄────────►  MCP server  ◄────────►  Your system
   e.g. Claude Code                (exposes tools)          (DB, API, files, SaaS)
```

Write the integration once as a server; every MCP-speaking agent gets it. That's the point — no per-app glue.

## What a server can expose

- **Tools** — actions the agent can invoke (query a DB, create a ticket, send a message).
- **Resources** — data the agent can read (files, records, documents).
- **Prompts** — reusable prompt templates the server offers.

## Transport

Servers commonly run over **stdio** (a local process the client launches) or over **HTTP/SSE** (a remote URL). Local stdio servers are great for filesystem and dev-tool access; hosted HTTP servers are how SaaS vendors (issue trackers, docs, CRMs) offer official connectors.

## MCP vs. skills vs. plain tools

- A **plain tool** is defined inline for one model call/app.
- An **MCP server** packages tools/data as a reusable service across agents.
- A **[skill](../02-skills/)** is instructions (behavior), not capability — it can *tell* the agent how to use an MCP server well.

They stack: a workflow might give the agent a Bash tool, a GitHub MCP server, a "open PR" skill, and delegate review to a subagent.

## In Claude Code

Claude Code is an MCP client. You register servers in its config, and their tools become available in-session. Because the harness is the client, the same MCP servers work whether the engine is Claude or [GLM](../00-getting-started/running-glm-with-claude-code.md) — MCP is a client-side capability, independent of the backend model.

## Security note

An MCP server can do real things (delete records, send emails). Only connect servers you trust, scope their credentials tightly, and prefer read-only where you can. Treat a connected server like giving the agent a set of keys.
