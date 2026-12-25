# Installing project-hub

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

Then connect Notion as described in [setup.md](../skills/project-hub/references/setup.md).
