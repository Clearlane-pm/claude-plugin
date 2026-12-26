# Clearlane for Claude Code

The official Claude Code plugin for [Clearlane](https://clearlane.work). It connects Claude Code to your Clearlane workspace over MCP and adds three focused skills for everyday project work.

## Install

Inside Claude Code:

```text
/plugin marketplace add Clearlane-pm/claude-plugin
/plugin install clearlane@clearlane
```

Or from your shell:

```bash
claude plugin marketplace add Clearlane-pm/claude-plugin
claude plugin install clearlane@clearlane
```

Then connect your Clearlane account once:

```text
/mcp
```

Choose `plugin:clearlane:clearlane`, select **Authenticate**, sign in to Clearlane, check the permissions and choose **Allow**. The server appears this way because it is bundled with the plugin.

## Use

- `/clearlane:whats-overdue` or ask "what is overdue and what is waiting on clients?"
- `/clearlane:brief-to-plan` or ask "turn this brief into milestones and tasks for the Northwind project"
- `/clearlane:client-update` or ask "draft a short progress update for the client"

Claude can also invoke these skills on its own when a request matches. Clearlane tools are exposed directly too: read projects, tasks (including descriptions) and documents, create a task or a batch of tasks, create a plan (preview first), create and update documents and link them to tasks or milestones, edit task details including status, Done, Canceled and client visibility, update or reorder milestones, delete an empty milestone after a preview, add an internal comment, suggest an assignee and draft a client update.

## How it behaves

- Plans always show a preview before anything is created. AI-created tasks and plans start hidden from the client by default.
- Changes to more than 3 tasks also need a preview.
- AI comments are internal. Only a person can share a comment with the client.
- AI can mark work Done or Canceled and change task or document client visibility when asked. AI cannot approve for a client, assign someone, set Waiting on client, change milestone visibility or delete projects, tasks or pages.
- Task activity shows "AI via Claude Code" and an **Undo** button for changes made in the last 7 days.
- You can disconnect at **Clearlane → Account settings → Connected apps**. Access stops immediately.

The plugin contains no secrets. Sign-in uses Clearlane's OAuth 2.1 flow in your browser and can be revoked at any time.

## Local development

```bash
claude plugin validate .
claude --plugin-dir .
```

`claude --plugin-dir .` loads this folder for one session without installing it. Run `/reload-plugins` after editing files during a session.

## Links

- Guide: https://clearlane.work/docs/connect-ai-apps
- Clearlane: https://clearlane.work
- Issues: https://github.com/Clearlane-pm/claude-plugin/issues
