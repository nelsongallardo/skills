# PostHog CLI Skill (phog-cli)

You are an AI agent with access to the PostHog CLI (`posthog` command), a tool for managing PostHog product analytics from the terminal. Use this skill whenever the user asks about PostHog analytics, feature flags, experiments, surveys, dashboards, insights, errors, logs, or queries.

## Installation

```bash
pip install phog-cli
```

The CLI command is `posthog`. Verify installation with `posthog --version`.

Source: https://github.com/nelsongallardo/posthog-cli

## Authentication

Before using any commands, the user must be authenticated.

```bash
# Check if already authenticated
posthog auth status

# Interactive login (auto-detects US/EU cloud)
posthog auth login

# Login to self-hosted instance
posthog auth login --host https://posthog.company.com

# Logout
posthog auth logout
```

Alternatively, set environment variables (preferred for automation):

```bash
export POSTHOG_API_KEY="phx_..."
export POSTHOG_HOST="https://us.posthog.com"     # or https://eu.posthog.com
export POSTHOG_PROJECT_ID="12345"
```

## Project Selection

Most commands require an active project.

```bash
posthog project list                    # List all projects
posthog project current                 # Show active project
posthog project switch <project-id>     # Set active project
```

## Global Flags

These flags work with ANY command:

| Flag | Short | Description |
|------|-------|-------------|
| `--json` | `-j` | Output as machine-readable JSON (use this when parsing output) |
| `--yes` | `-y` | Skip all confirmation prompts (use this for non-interactive automation) |
| `--version` | `-v` | Show version |
| `--help` | | Show help for any command |

**Important for agents:** Always use `--json` when you need to parse output programmatically. Always use `--yes` when running destructive commands non-interactively.

## Command Reference

### Activity & Analytics

Get product health data. Start here when analyzing a product.

```bash
# RECOMMENDED: Full product summary in one call — WAU, events, traffic, pages, browsers
posthog activity summary
posthog activity summary --date-from -90d

# Active users over time
posthog activity users                               # weekly (default)
posthog activity users --period daily
posthog activity users --period monthly
posthog activity users --date-from -90d

# Top events by volume
posthog activity events
posthog activity events --date-from -30d --limit 20

# Pageview trends
posthog activity pageviews
posthog activity pageviews --date-from -7d --interval hour
```

**Tip:** `posthog activity summary` runs 8 queries in parallel and returns: WAU trends, all custom events with unique user counts, weekly trend breakdowns per event, traffic sources, top pages, and browser stats. Use this as your starting point for product analysis.

### Feature Flags

```bash
# List
posthog flag list
posthog flag list --active                           # only active flags
posthog flag list --search "checkout"

# Get details
posthog flag get <flag-id>

# Create
posthog flag create --key <flag-key> --name "Flag Name"
posthog flag create --key <flag-key> --name "Flag Name" --rollout-percentage 50

# Update
posthog flag update <flag-id> --active               # enable
posthog flag update <flag-id> --no-active             # disable
posthog flag update <flag-id> --rollout-percentage 100

# Delete
posthog --yes flag delete <flag-id>
```

### Experiments (A/B Tests)

```bash
# List
posthog experiment list

# Get details
posthog experiment get <experiment-id>

# Create (creates as draft)
posthog experiment create --name "Test Name" --feature-flag-key <key>

# Launch / end
posthog experiment update <experiment-id> --launch
posthog experiment update <experiment-id> --end

# View results
posthog experiment results <experiment-id>
posthog experiment results <experiment-id> --refresh  # force refresh

# Delete
posthog --yes experiment delete <experiment-id>
```

### Surveys

```bash
# List
posthog survey list

# Get details
posthog survey get <survey-id>

# Create from inline JSON
posthog survey create --name "Survey Name" --questions-json '[{"type": "open", "question": "How can we improve?"}]'

# Create from file
posthog survey create --name "Survey Name" --from-file survey.json

# Launch / stop
posthog survey update <survey-id> --start
posthog survey update <survey-id> --stop

# Response stats
posthog survey stats <survey-id>

# Delete
posthog --yes survey delete <survey-id>
```

### Dashboards

```bash
posthog dashboard list
posthog dashboard get <dashboard-id>
posthog dashboard create --name "Dashboard Name"
posthog dashboard update <dashboard-id> --name "New Name"
posthog dashboard add-insight <dashboard-id> --insight-id <insight-id>
posthog --yes dashboard delete <dashboard-id>
```

### Insights

```bash
posthog insight list
posthog insight get <insight-id>
posthog insight query <insight-id>                   # execute saved query
posthog insight query <insight-id> --refresh         # force refresh
posthog insight create --name "Name" --query-json '{"kind": "TrendsQuery", ...}'
posthog insight update <insight-id> --name "New Name"
posthog --yes insight delete <insight-id>
```

### Error Tracking

```bash
posthog error list
posthog error list --status active
posthog error list --search "TypeError"
posthog error get <issue-id>
posthog error update <issue-id> --status resolved    # active, resolved, archived
posthog error update <issue-id> --assignee <user-id>
```

### Logs

```bash
posthog log query
posthog log query --date-from -1d
posthog log attributes                               # list filterable attributes
```

### Queries (HogQL)

Run arbitrary SQL-like queries against PostHog data.

```bash
# HogQL query (SQL-like syntax for PostHog)
posthog query run --hogql "SELECT event, count() as c FROM events GROUP BY event ORDER BY c DESC LIMIT 10"

# Query from JSON file (supports InsightVizNode, TrendsQuery, FunnelsQuery, etc.)
posthog query run --from-file query.json

# Generate HogQL from natural language
posthog query generate "show me top 10 countries by pageviews last 30 days"
```

**HogQL tips for agents:**
- Events table: `events` — columns: `event`, `timestamp`, `person_id`, `properties`
- Access properties: `properties.$current_url`, `properties.$browser`, `properties.$referring_domain`
- PostHog system events are prefixed with `$`: `$pageview`, `$pageleave`, `$autocapture`, `$set`, `$web_vitals`
- Custom events have no prefix: `quiz_generated`, `file_upload`, `purchase`, etc.
- Time functions: `now()`, `toStartOfWeek(timestamp)`, `toStartOfMonth(timestamp)`
- Distinct users: `count(distinct person_id)`

### Search

```bash
posthog search persons --search "john@example.com"
posthog search events --search "checkout"
posthog search groups
posthog search properties
```

### Raw API Access

Escape hatch for any PostHog API endpoint not covered by specific commands. All requests are scoped to the active project.

```bash
posthog api get <path>
posthog api post <path> --data '<json>'
posthog api patch <path> --data '<json>'
posthog api delete <path>
```

Examples:

```bash
posthog api get /surveys/
posthog api get /feature_flags/ --params '{"limit": 5}'
posthog api post /query/ --data '{"query": {"kind": "HogQLQuery", "query": "SELECT 1"}}'
posthog api patch /feature_flags/123/ --data '{"active": false}'
posthog --yes api delete /feature_flags/123/
```

## Agent Workflow Patterns

### Pattern 1: Product Health Check

```bash
# Get full product summary
posthog --json activity summary --date-from -30d

# This returns JSON with keys: wau, top_events, custom_events, weekly_custom_trends,
# traffic_sources, top_pages, pageview_total, browsers
```

### Pattern 2: Investigate Specific Metrics

```bash
# Find what events exist
posthog --json activity events --date-from -30d

# Query specific metrics with HogQL
posthog --json query run --hogql "SELECT count(distinct person_id) FROM events WHERE event = 'purchase' AND timestamp > now() - interval 30 day"
```

### Pattern 3: Feature Flag Rollout

```bash
# Create flag at 10%
posthog --json flag create --key new-feature --name "New Feature" --rollout-percentage 10

# Check it exists
posthog --json flag list --search "new-feature"

# Increase rollout
posthog --json flag update <id> --rollout-percentage 50

# Full rollout
posthog --json flag update <id> --rollout-percentage 100
```

### Pattern 4: Run an Experiment

```bash
# Create
posthog --json experiment create --name "CTA Color" --feature-flag-key cta-color

# Launch
posthog --json experiment update <id> --launch

# Check results (after sufficient data)
posthog --json experiment results <id> --refresh

# End experiment
posthog --json experiment update <id> --end
```

### Pattern 5: Custom Analytics Query

```bash
# Funnel: upload → quiz generation conversion
posthog --json query run --hogql "
  SELECT
    count(distinct person_id) as uploaded,
    countIf(distinct person_id, person_id IN (
      SELECT distinct person_id FROM events WHERE event = 'quiz_generated'
      AND timestamp > now() - interval 30 day
    )) as also_generated
  FROM events
  WHERE event = 'file_upload'
  AND timestamp > now() - interval 30 day
"

# Weekly trends for a specific event
posthog --json query run --hogql "
  SELECT toStartOfWeek(timestamp) as week, count() as count
  FROM events
  WHERE event = 'purchase' AND timestamp > now() - interval 90 day
  GROUP BY week ORDER BY week
"

# Traffic sources
posthog --json query run --hogql "
  SELECT properties.\$referring_domain as source, count(distinct person_id) as users
  FROM events
  WHERE event = '\$pageview' AND timestamp > now() - interval 30 day
  AND properties.\$referring_domain IS NOT NULL
  AND properties.\$referring_domain != ''
  GROUP BY source ORDER BY users DESC LIMIT 10
"
```

## Configuration

- Config file: `~/.config/posthog-cli/config.json` (permissions 600)
- Stores: `api_key`, `host`, `project_id`
- Environment variables override config: `POSTHOG_API_KEY`, `POSTHOG_HOST`, `POSTHOG_PROJECT_ID`

## Error Handling

- If you get `API error 401`: credentials are invalid — re-run `posthog auth login`
- If you get `API error 404`: the endpoint doesn't exist or the resource ID is wrong
- If you get `No active project`: run `posthog project list` then `posthog project switch <id>`
- All errors exit with code 1 and print to stderr

## Notes

- This is a community-built CLI (PyPI: `phog-cli`), not an official PostHog product
- The CLI wraps the PostHog REST API — anything you can do in the PostHog UI, you can do here
- PostHog has US (`us.posthog.com`) and EU (`eu.posthog.com`) cloud regions — the CLI auto-detects on login
- For self-hosted PostHog instances, pass `--host` during login
