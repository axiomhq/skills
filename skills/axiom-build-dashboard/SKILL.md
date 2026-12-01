---
name: axiom-build-dashboard
description: Design, create, edit, and migrate Axiom dashboards. Use when selecting measurements, charts, filters, or investigation paths, or adapting dashboards from Grafana or Splunk.
---

# Axiom dashboards

Build dashboards that help readers answer questions and decide what to do next.

Use connected [Axiom MCP](https://axiom.co/docs/console/intelligence/mcp-server)
tools for discovery, queries, and dashboard changes.
Follow their current schemas for supported configuration.
Keep these operations in the same organization.

If the required connection or access is missing, resolve it before continuing
the blocked operation.

## Workflow

1. Define the reader, questions, and scope.
   Reuse an existing dashboard when it already serves that purpose.

2. For migrations, follow the Migration reference.
   Establish what the source dashboard measures and what must carry over.

3. For new or changed measurements, discover the dataset kind, field or metric names, types, and relevant metadata.
   Use APL for events and traces, and MPL for MetricsDB.
   Define each measurement's filters, grouping, aggregation, units, and time behavior.
   Saved queries follow dashboard time unless an intentional override applies.
   Bind filters explicitly in the queries that consume them.
   For a blocked requested measurement, add a Note with the blocker and required data.

4. Choose charts that make the answer clear.
   Lead with the overview, group supporting detail, and provide a path into investigation.
   Use clear titles and units.
   Preserve relevant filters and time context between views.

5. Run each new or changed query over an explicit, representative period.
   Include dynamic filter queries and every query in a chart.
   Check returned values, units, grouping, and series counts against the intended measurement.
   Report missing data, execution errors, and unsupported behavior.

6. Apply the requested change using the current MCP schema.
   Use `createDashboard` for creation and `updateDashboardChart` for edits within an existing chart.
   For added or removed charts, layout, sections, or dashboard configuration, use `replaceDashboard` with the complete current document.

For edits, read the saved dashboard immediately before writing.
Omit `overwrite` and `version` to use the MCP defaults.
Default writes do not check for concurrent edits.
Preserve unrelated content, configuration, and ownership.
If you find concurrent changes, reconcile the requested edit with the current document.
If a write fails without a clear result, read the current state before retrying.
Integration dashboards are read-only.

For new dashboards, use the intended visibility.
Read back the saved result and return the MCP link with any remaining limitations.
Distinguish query execution and saved configuration from observed chart rendering.

## References

| Read when | Source |
| --- | --- |
| Selecting measurements, charts, or investigation paths | [Design](references/design.md) |
| Constructing a dashboard document or changing query language | [Composition](references/composition.md) |
| Adapting an existing dashboard to Axiom | [Migration](references/migration.md) |
| Discovering or querying telemetry | [Dataset tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#datasets), [APL queries](https://axiom.co/docs/console/intelligence/mcp-server/tools#query), and [metrics tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#metrics) |
| Building charts from metrics | [MPL](https://axiom.co/docs/mpl/introduction) and [histograms and summaries](https://axiom.co/docs/mpl/histograms-summaries) |
| Configuring charts, filters, or sections | [Elements](https://axiom.co/docs/dashboard-elements/create), [filters](https://axiom.co/docs/query-data/filters), and [sections](https://axiom.co/docs/dashboards/sections) |
| Setting time, comparisons, refresh, or visibility | [Dashboard configuration](https://axiom.co/docs/dashboards/configure) |
| Adding deployment or incident markers | [MCP annotation tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#annotations) |
| Creating or editing saved dashboards | [MCP dashboard tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#dashboards) |

## Example

Acme is moving its checkout dashboard from Grafana to Axiom.
On-call engineers use it to find failing or slow checkout routes.

| Step | Checkout example |
| --- | --- |
| 1. Define | Focus on checkout failures, latency, and routes that need investigation. |
| 2. Migrate | Capture the source formulas, filters, units, and variables. |
| 3. Measure | Match checkout request data. Keep failed and total requests within the same scope. |
| 4. Design | Show failure rate and latency, followed by route breakdowns and matching requests. |
| 5. Test | Compare source and Axiom results for the same period and filters. Record unmatched measurements. |
| 6. Apply | Save through MCP, read back the dashboard, and return its link with remaining limitations. |
