# Dashboard migration

Rebuild existing dashboards as native Axiom dashboards.
Preserve their measurements and make conversion changes visible.

## Workflow

1. Read the source dashboard definition.
   Inventory panels, queries, variables, transformations, links, and
   referenced definitions.
   For Grafana exports, follow [Grafana source inventory](migration/grafana.md).
   For Splunk exports, follow [Splunk source inventory](migration/splunk.md).

2. Assess query and chart compatibility separately.
   Record native translations, required changes, unresolved mappings,
   and unsupported behavior.

3. Resolve the Axiom datasets, fields, and metrics.
   Use explicit mappings or platform discovery.
   Keep missing or ambiguous mappings visible.
   Discover metric types, temporality, units, and tag types before choosing calculations.
   Retain unresolved selectors as blockers.

4. Translate queries using the Query translation guidance below.
   Preserve the measurement, selectors, grouping, calculation windows, and transformations.
   Resolve conflicts between queries, transformations, and descriptions before accepting a translation.
   Rebuild charts, filters, and navigation using the current MCP schema.

5. When Axiom access is available, run bounded native queries.
   Distinguish syntax-only checks, successful execution with results,
   successful execution without results, and execution errors.

6. If results from both systems are available, compare each panel over the same period and filters.
   Otherwise, report that result equivalence remains unverified.
   Record differences in calculations, grouping, units, and data coverage.
   Preserve intentional panel time overrides and fixed intervals unless a change is accepted.

7. Review the conversion changes.
   Account for every source panel.
   Record its target chart IDs, a deferred Note, or an accepted exclusion.
   Retain deferred panels as Notes that explain the blocker and required data.

8. Create or update the target dashboard.
   If Terraform manages it, change its source configuration.
   Follow the entrypoint workflow for dashboard writes and readback.

## Query translation

| Source language | Guidance |
| --- | --- |
| PromQL | [Migrate PromQL queries to Axiom](https://axiom.co/docs/mpl/migrate-metrics) |
| SPL | [Migrate SPL queries to APL](https://axiom.co/docs/apl/guides/splunk-cheat-sheet) and [axiom-spl-to-apl](../../axiom-spl-to-apl/SKILL.md) |

Execution through a compatibility layer does not establish that a query
works directly in Axiom. Assess the native APL or MPL candidate.
