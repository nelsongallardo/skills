# Skills

A collection of [Agent Skills](https://agentskills.io) for AI coding agents. Each skill follows the open standard and works across compatible agents.

## Available Skills

| Skill | Description | Install |
|-------|-------------|---------|
| [posthog-cli](posthog-cli/) | Manage PostHog analytics — feature flags, experiments, surveys, dashboards, queries, and more | `pip install phog-cli` |

## Usage

Copy a skill directory into your agent's skills folder:

- **Personal** (all projects): `~/.claude/skills/`
- **Project** (this repo only): `.claude/skills/`
- **Any compatible agent**: follow your agent's [skill installation docs](https://agentskills.io)

Each skill is a directory containing a `SKILL.md` entrypoint and optional reference files.

## Contributing

PRs welcome. Follow the [Agent Skills specification](https://agentskills.io/specification):

1. Create a directory named after your skill (lowercase, hyphens only)
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`) and markdown instructions
3. Keep `SKILL.md` under 500 lines — split details into `references/`
4. Directory name must match the `name` field in frontmatter

## License

MIT
