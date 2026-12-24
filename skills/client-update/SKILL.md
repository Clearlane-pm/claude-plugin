---
name: client-update
description: Draft a client progress update from client-visible Clearlane data. Use when the user asks for a client update, status email or project summary for a client.
---

Use the Clearlane MCP tools that are connected to this session.

If the Clearlane tools are not available or return an authentication error, stop and tell the user:
"Clearlane is not signed in yet. Run /mcp, choose plugin:clearlane:clearlane, select Authenticate, and choose Allow in the browser. Then ask me again."

When the tools are available:

1. Find the project id with the Clearlane `read` tool (`entity: "projects"`) if the user gave a project name instead of an id. Ask if the match is ambiguous.
2. Call `draft_client_update` with the project id. Add `since` when the user asks for a period such as "this week", resolved as a `YYYY-MM-DD` date. Choose `tone: "short"`, `"normal"` or `"detailed"` according to the request, defaulting to `"normal"`.
3. Present the returned draft exactly as a draft the user can edit. State clearly that it was not sent and that Clearlane's draft only uses client-visible items.
4. Never invent progress that is not in the draft and never send anything yourself.
