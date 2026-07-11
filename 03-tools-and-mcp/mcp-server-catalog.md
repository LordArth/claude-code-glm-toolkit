# MCP server catalog

A starting map of useful MCP servers by category. Availability and exact names change fast — check each vendor's current docs — but the categories are stable and show what's possible.

## Dev & code

- **Filesystem** — read/write local files under a scoped root.
- **Git / GitHub / GitLab** — issues, PRs, repo browsing.
- **Database** (Postgres, SQLite, etc.) — run scoped queries.
- **Fetch / web** — retrieve and parse web pages.
- **Sentry / error trackers** — pull stack traces into context.

## Productivity & docs

- **Notion** — read/write pages and databases.
- **Google Drive / Docs / Sheets** — search and read documents.
- **Slack** — read channels, post messages.
- **Linear / Jira / Asana** — task and issue management.

## Design & content

- **Figma** — pull design context into code workflows.
- **Canva** — generate and manage designs.

## Data & search

- **Web search** — live search as a tool.
- **Memory / knowledge stores** — persistent notes across sessions.

## How to choose

1. **Prefer official servers** from the vendor over third-party wrappers for anything touching real data.
2. **Read-only first.** Start with servers that only read; add write access deliberately.
3. **Least privilege.** Scope tokens to the specific project/workspace.
4. **Fewer, sharper.** Every connected server adds tools to the agent's menu; too many dilute routing. Connect what a given task needs.

## Building your own

If nothing fits, [build one](building-mcp-servers.md) — it's a small server and it becomes reusable across every agent you run. The best internal MCP servers wrap your own systems: your deploy pipeline, your data warehouse, your ticketing.
