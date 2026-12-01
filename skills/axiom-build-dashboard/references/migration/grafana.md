# Grafana migration

Read the complete dashboard definition before translating its panels.
Keep the original export unchanged.

## Source inventory

1. Identify the export format: Classic JSON, an API response containing
   `dashboard`, or a Grafana V1/V2 resource.
   Follow the [Grafana dashboard model](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/view-dashboard-json-model/)
   for the source structure.

2. Include panels inside nested Classic rows.
   For V2 resources, inventory `spec.elements` and their placements in `spec.layout`.
   Retain each panel's source ID and location in the definition.

3. Capture the following information for each panel.
   Include every query target and the dependencies that contribute
   to its displayed result.
   Record whether query outputs are displayed separately or combined into a calculated result.
   Follow [Grafana query processing](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/)
   for queries, expressions, transformations, and summary calculations.

| Aspect | Capture |
| --- | --- |
| Identity | Source ID, title, description, and visualization type |
| Data | Data sources, query languages, query text, target IDs, and expressions |
| Execution | Query type, hidden state, minimum interval, and maximum data points, where supported |
| Dependencies | Referenced queries, recording rules, library panels, and ordered transformations |
| Controls | Variables, defaults, available values, and repeat settings |
| Time | Dashboard range, timezone, refresh, and panel overrides |
| Display | Units, field overrides, summary calculations, thresholds, legends, and axes |
| Navigation | Links and annotations |

Keep unknown fields and unresolved references visible in the inventory.
Record missing definitions before assessing the affected panel's compatibility.
