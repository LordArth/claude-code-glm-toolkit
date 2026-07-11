# MCP server template

A minimal, working MCP server (TypeScript). See ../03-tools-and-mcp/building-mcp-servers.md for the full walkthrough.

## Install

```bash
npm install @modelcontextprotocol/sdk zod
```

## server.ts

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "<server-name>", version: "1.0.0" });

server.tool(
  "<tool_name>",
  "<Describe WHEN to use this tool, not just what it does.>",
  {
    // One documented, typed param per line. Use enums for closed sets.
    query: z.string().describe("<what this is, with an example value>"),
  },
  async ({ query }) => {
    try {
      const result = await doTheThing(query); // <-- your logic
      return { content: [{ type: "text", text: JSON.stringify(result) }] };
    } catch (err) {
      // Return actionable errors, not thrown exceptions.
      return { content: [{ type: "text", text: `Error: ${(err as Error).message}` }] };
    }
  }
);

const transport = new StdioServerTransport();
await server.connect(transport);

async function doTheThing(query: string): Promise<unknown> {
  // TODO: implement
  return { query };
}
```

## Register with Claude Code

```json
{
  "mcpServers": {
    "<server-name>": { "command": "node", "args": ["./server.js"] }
  }
}
```

Restart the session, then confirm the tool appears. Confirm the current
registration syntax against the live docs — config keys change occasionally.

## Checklist

- [ ] Few, sharp tools — not a do-everything tool.
- [ ] Every param has a description with an example value.
- [ ] Errors are returned as text, not thrown.
- [ ] Credentials scoped to least privilege.
- [ ] Tested in isolation (MCP Inspector) before wiring into an agent.
