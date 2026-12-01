# Dashboard Panels

## Overview

The Cost Control dashboard provides visibility into Axiom usage patterns and helps identify optimization opportunities.

## Data sources

Read [Audit logs](https://axiom.co/docs/reference/audit-log) and
[Optimize usage](https://axiom.co/docs/reference/optimize-usage)
for event types and usage units.
Verify the available fields in the selected datasets.

Use hourly usage events for ingest and billable query-work totals.
Use per-query cost events for actor and query-cost attribution.
Use execution events or query history for observed query counts.
Cost events alone do not establish a complete query count.

State which query types and history periods the assessment covers.

## Panel Reference

### KPI Row 1

| Panel | Query | Purpose |
|-------|-------|---------|
| **Total Ingest** | Sum of `properties.hourly_ingest_bytes` | Total data ingested in period |
| **Daily Burn Rate** | Total / elapsed days in the covered period | Average daily consumption |
| **30-Day Projection** | Daily rate × 30 | Estimated ingest over 30 days |
| **% Over Contract** | (Projected - Contract) / Contract | How far over budget |

### KPI Row 2

| Panel | Query | Purpose |
|-------|-------|---------|
| **Required Cut** | 0 if projected usage is at or below contract, otherwise (Projected - Contract) / Projected | Proportionate reduction needed |
| **Week-over-Week** | (This week - Last week) / Last week | Growth trend |
| **Query Cost (GB·ms)** | Sum of `properties.hourly_billable_query_gbms` | Recorded billable query work |
| **Datasets with Recorded Usage** | Distinct datasets in the selected usage records | Observed dataset coverage |

Require a positive contract for contract-based measurements.
When projection is at or below contract, report that no cut is needed.
Leave percentage changes undefined when the previous period is zero.

Establish the covered period before calculating a daily rate.
Include quiet intervals and report collection gaps.
Label projections with their duration and the assumption that the observed rate continues.

For week-over-week comparisons, match duration and coverage.
State whether the periods are rolling windows or calendar periods.

### Time Series

| Panel | Dimensions | Purpose |
|-------|------------|---------|
| **Daily Ingest by Dataset** | Time × Dataset | Trend visualization |
| **Daily Query Cost by Dataset** | Time × Dataset | Query cost trends |
| **Queries per User** | Time × User | User activity patterns |

### Tables

| Panel | Columns | Purpose |
|-------|---------|---------|
| **Top Datasets by Ingest** | Dataset, Ingest GB, Query GB·ms | Biggest consumers |
| **Lowest Work/GB** | Dataset, Ingest GB, Query GB·ms, Work/GB | Query-use review candidates |
| **Top Orgs by Usage** | Org, Ingest GB, Query GB·ms, Datasets | Multi-org breakdown |
| **Top Ingest Movers (WoW)** | Dataset, This Week, Last Week, Delta | Growth drivers |
| **Top Users by Query Cost** | User, Cost GB·ms, Queries | Query cost attribution |
| **Top Expensive Queries** | User, Cost GB·ms, Query | Individual expensive queries |
| **Query Filter Patterns** | Dataset, Field, Op, Value, Queries | How data is queried |

### Query filter patterns

Use query history for the selected organization, dataset, and period.
Inspect the fields, operators, and values used in filters.
Count query uses separately from ingest volume.
Report queries that cannot be parsed or attributed to the selected dataset.
Do not treat a shallow scan of the query tree as complete coverage.

Use these observations in the [optimization workflow](../SKILL.md).
No recorded use in the selected period establishes a review candidate, not permission to discard data.

## SmartFilters

Choose filters for the requested scope.
Follow [Dashboard filters](https://axiom.co/docs/query-data/filters)
for binding, defaults, and dependencies.

| Filter | Source | Purpose |
|--------|--------|---------|
| **Organization** | Verified organization context | Scope to the selected organization |
| **Dataset** | Dataset identity for the selected event type | Scope supported measurements to a dataset |
| **Actor** | Available actor identity | Scope per-query activity |
| **Contract** | Budget amount, unit, and period | Compare matching contract and projection periods |

Interpret `resource.id` with `resource.type` for each event type.
Apply actor filters to attributed query activity.
Keep unattributed activity visible.
Report measurements that cannot support a requested filter.

## Work/GB Metric

Work/GB = recorded query cost (GB·ms) ÷ ingested GB for the same period.

Report the value and period.
If ingest is zero, leave the ratio undefined.
Use query history to establish observed use and coverage.
Review retention requirements before recommending changes to data collection.

## Dashboard configuration

For chart layout, units, thresholds, and filters, follow
[Design](../../axiom-build-dashboard/references/design.md).
Keep dashboard time consistent with the selected analysis period.
Follow [Dashboard configuration](https://axiom.co/docs/dashboards/configure)
for time, refresh, and visibility settings.
