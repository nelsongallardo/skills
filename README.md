# Skills

A collection of skill files for AI coding agents. Each skill teaches an agent how to use a specific tool, CLI, or workflow.

## What are skills?

Skills are markdown files that give AI agents the context they need to use a tool effectively. They include installation instructions, command references, usage patterns, and tips — everything an agent needs to go from zero to productive.

## Available Skills

| Skill | Description | Install |
|-------|-------------|---------|
| [posthog-cli](posthog-cli.md) | Manage PostHog analytics — feature flags, experiments, surveys, dashboards, queries, and more | `pip install phog-cli` |

## Usage

Point your AI agent to the raw URL of a skill file, or include it in your agent's system prompt / context.

## Contributing

PRs welcome. Each skill should be a single markdown file with:

1. A brief description of what the tool does
2. Installation instructions
3. Authentication / setup
4. Complete command reference with examples
5. Common workflow patterns
6. Error handling tips

## License

MIT
