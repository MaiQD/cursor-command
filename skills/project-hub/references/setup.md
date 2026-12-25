# Setup

## 1. Install the skill

**Hermes**, straight from GitHub:

```bash
hermes skills tap add maiqd/agent-skills
hermes skills install maiqd/agent-skills/project-hub
```

Or clone the repo and point Hermes at it in `~/.hermes/config.yaml`, so that `git pull` updates the skill:

```yaml
skills:
  external_dirs:
    - ~/code/agent-skills/skills   # wherever you cloned it
```

**Claude Code:** copy or symlink `skills/project-hub` into `~/.claude/skills/`.

**GitHub Copilot:** copy or symlink it into `~/.copilot/skills/` or `~/.agents/skills/`.

## 2. Connect Notion

**Hermes:**

```bash
hermes mcp add notion --url https://mcp.notion.com/mcp --auth oauth
```

Sign in when the browser opens and pick the workspace that holds your projects. In a chat that is already open, run `/reload mcp`.

**Other agents:** add `https://mcp.notion.com/mcp` as a remote MCP server and sign in.

Then try: `/project-hub where do my projects stand?`

## 3. Create the hub (once per workspace)

Agent steps. Do these only after the user agrees, and check what exists first.

1. Look for databases that already hold projects and tasks. **Reuse them.** Only create `Projects` or `Tasks` if there is nothing suitable. Ask when it isn't clear which is in use.
2. Create a page titled `Project Hub` next to them.
3. Create two databases in that page. Relations to the existing databases are one-way, so the user's own databases don't change.

   `Project Phases`

   ```sql
   CREATE TABLE (
     "Phase" TITLE,
     "Project" RELATION('<projects data source id>'),
     "Status" STATUS('Planned':gray:to_do, 'Active':blue:in_progress, 'Paused':yellow:in_progress, 'Done':green:complete, 'Dropped':red:complete),
     "Order" NUMBER,
     "Dates" DATE,
     "Goal" RICH_TEXT,
     "Done when" RICH_TEXT,
     "Tasks" RELATION('<tasks data source id>')
   )
   ```

   `Project Docs`

   ```sql
   CREATE TABLE (
     "Doc" TITLE,
     "Type" SELECT('PRD':blue, 'ADR':purple, 'RFC':orange, 'Note':gray),
     "Status" STATUS('Draft':gray:to_do, 'In review':yellow:in_progress, 'Accepted':green:complete, 'Superseded':brown:complete, 'Rejected':red:complete),
     "Project" RELATION('<projects data source id>'),
     "Phase" RELATION('<project phases data source id>', DUAL 'Docs'),
     "Summary" RICH_TEXT,
     "Decided on" DATE,
     "Created" CREATED_TIME
   )
   ```

4. Add a timeline view named `Roadmap` to Project Phases, using `Dates`. Add a view named `Needs a decision` to Project Docs, showing `Draft` and `In review`.
5. Create PRD, ADR and RFC templates in Project Docs from `templates.md`.
6. On the hub page, write how the pieces fit together, and link the projects and tasks databases.
