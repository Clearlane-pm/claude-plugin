---
name: brief-to-plan
description: Turn a brief into a Clearlane milestone, task and subtask plan with a preview before applying. Use when the user wants to break down a brief, plan a project or add several tasks to Clearlane.
---

Use the Clearlane MCP tools that are connected to this session.

If the Clearlane tools are not available or return an authentication error, stop and tell the user:
"Clearlane is not signed in yet. Run /mcp, choose plugin:clearlane:clearlane, select Authenticate, and choose Allow in the browser. Then ask me again."

When the tools are available:

1. Find the project. If the user gave a project id, use it. Otherwise call the Clearlane `read` tool with `entity: "projects"` and match by name. If more than one project matches, ask the user which one.
2. Build the plan using only milestones, tasks and subtasks. Allowed fields are milestone `name`, `description`, `due_date`, `tasks`; task `title`, `description`, `priority`, `start_date`, `due_date`, `subtasks`; subtask `title` and `due_date`. Never add assignees, status, Done, approvals, Waiting on client, client visibility or labels. Keep the plan at 100 nodes or fewer.
3. Generate one stable `idempotency_key` for this plan and keep using it for the preview and the apply.
4. Call the Clearlane `create_plan` tool without `confirm`. Show the user the summary and the main milestone/task titles. Explain that new items start hidden from the client and that nothing has been created yet.
5. Ask for explicit approval. Only after the user says yes, call `create_plan` again with the same project, `idempotency_key` and plan, plus `confirm: { "preview_token": "<token from the preview>" }`. Do not change the plan between preview and apply.
6. If the preview expired, request a new preview and show it again. After applying, report the created milestone/task subtask counts and tell the user the change can be undone from the task activity within 7 days.
