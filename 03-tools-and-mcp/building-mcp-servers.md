# Building MCP servers

A minimal, working server so the concept stops being abstract. This uses the TypeScript SDK; a Python SDK exists too with the same shape.

## Install

```bash
npm install @modelcontextprotocol/sdk
```

## A minimal stdio server

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "orders", version: "1.0.0" });

server.tool(
  "search_orders",
  "Search customer orders by email or order ID.",
  { query: z.string().describe("An email or an order ID like ORD-12345.") },
  async ({ query }) => {
    const results = await db.searchOrders(query); // your logic
    return { content: [{ type: "text", text: JSON.stringify(results) }] };
  }
);

const transport = new StdioServerTransport();
await server.connect(transport);
```

## Register it with Claude Code

Add the server so the client launches it. Conceptually:

```json
{
  "mcpServers": {
    "orders": { "command": "node", "args": ["./orders-server.js"] }
  }
}
```

Restart the session; `search_orders` is now a tool the agent can call. Confirm the current registration syntax against the live docs — config keys occasionally change.

## Design guidance

- **Expose few, sharp tools.** Ten fuzzy tools are worse than three clear ones. See [tool definitions](tool-definitions.md).
- **Return structured text** (JSON is fine) the model can parse and reason over.
- **Fail loudly but gracefully** — informative error strings, not exceptions that crash the transport.
- **Scope credentials.** The server holds the keys; give it the least access that works.
- **Log tool calls** during development so you can see what the agent actually invoked.

## Testing

Use the MCP Inspector (a dev tool from the MCP project) to call your tools manually before wiring them into an agent. Verify inputs, outputs, and error paths in isolation first.
