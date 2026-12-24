---
name: whats-overdue
description: Summarize what is overdue in Clearlane and what is waiting on clients. Use when the user asks what is overdue, what needs attention, or what is waiting on a client.
---

Use the Clearlane MCP tools that are connected to this session.

If the Clearlane tools are not available or return an authentication error, stop and tell the user:
"Clearlane is not signed in yet. Run /mcp, choose plugin:clearlane:clearlane, select Authenticate, and choose Allow in the browser. Then ask me again."

When the tools are available:

1. Call the Clearlane `read` tool with `entity: "tasks"` and `filters: { "overdue": true }`.
2. Call the Clearlane `read` tool with `entity: "tasks"` and `filters: { "waiting_on": "client" }`.
3. Summarize both groups for the user. Start with the counts. Then list the most relevant tasks with the project, milestone, title and due date when present. Do not invent tasks, dates or projects that are not in the tool output.
4. If a list is empty, say so plainly. Do not change anything; this skill only reads.
