# Installing the Notion skills

- `project-hub`: roadmaps, phases, PRDs, ADRs and RFCs
- `week-planner`: planning weeks and days across several jobs. It uses the Project Hub page, so set up `project-hub` first.

**Hermes**, straight from GitHub:

```bash
hermes skills tap add maiqd/agent-skills
hermes skills install maiqd/agent-skills/project-hub
hermes skills install maiqd/agent-skills/week-planner
```

Or clone the repo and point Hermes at it in `~/.hermes/config.yaml`, so that `git pull` updates the skill:

```yaml
skills:
  external_dirs:
    - ~/code/agent-skills/skills   # wherever you cloned it
```

**Claude Code:** copy or symlink both skill folders into `~/.claude/skills/`.

**GitHub Copilot:** copy or symlink them into `~/.copilot/skills/` or `~/.agents/skills/`.

Then connect Notion as described in [setup.md](../skills/project-hub/references/setup.md).
