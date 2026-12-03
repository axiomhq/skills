# axiom-control-costs

Assess ingest and query usage to find candidates for cost reduction.
Follow [SKILL.md](SKILL.md) for analysis, recommendations, dashboards, and monitors.

## Installation

```bash
npx skills add axiomhq/skills
```

## Prerequisites

Use the requirements for the selected phases.

| Operation | Requirements |
| --- | --- |
| Usage queries | Authenticated [Axiom MCP](https://axiom.co/docs/console/intelligence/mcp-server) and access to the selected audit dataset |
| Query-use analysis | Query history and the datasets being inspected |
| Local analysis | Python 3.10+, Bash, and `jq` |
| Dashboard operations | [Axiom dashboards](../axiom-build-dashboard/SKILL.md) |
| Monitor and notifier operations | [Axiom alerting](../axiom-alerting/SKILL.md) |

Keep MCP calls and exported results in the selected organization.
Local helpers consume files without credentials or network access.

## Guides

| Read when | Guide |
| --- | --- |
| Establishing usage and the review queue | [Usage](reference/usage.md) |
| Preparing queries or analyzing exported results | [Analysis workflow](reference/analysis-workflow.md) |
| Selecting cost alert conditions | [Cost monitors](reference/monitor-strategy.md) |
| Selecting dashboard measurements | [Dashboard panels](reference/dashboard-panels.md) |
| Presenting findings and coverage | [Analysis report](reference/analysis-report-template.md) |
