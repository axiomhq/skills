# Splunk migration

Read the complete dashboard definition before translating its panels.
Keep the original export unchanged.

## Source inventory

1. Identify whether the source uses Classic Simple XML or Dashboard Studio JSON.
   Follow the [Simple XML reference](https://help.splunk.com/en/splunk-enterprise/create-dashboards-and-reports/simple-xml-dashboards/10.6/simple-xml-reference/simple-xml-reference)
   or [Dashboard Studio definition](https://help.splunk.com/en/splunk-enterprise/create-dashboards-and-reports/dashboard-studio/10.6/source-code-editor/what-is-a-dashboard-definition)
   for its structure.

2. Trace each visualization to its data sources.
   For search-backed visualizations, follow the complete search chain.
   Retain available panel, visualization, and search IDs,
   plus their locations in the definition.

3. Capture the following information for each visualization.
   Include inherited defaults and the options that override them.

| Aspect | Capture |
| --- | --- |
| Identity | Source app, IDs, titles, descriptions, and visualization types |
| Data | Data source types and IDs, query language and text, index and sourcetype filters, and embedded data |
| Dependencies | Base searches, post-process or chain searches, referenced panels and reports, search macros, and lookups |
| Controls | Inputs, token defaults, dynamic choices, submission behavior, and visibility conditions |
| Token updates | Actions on load, input changes, search events, and drilldowns |
| Time | Search ranges, time tokens, refresh, and saved-search schedules |
| Display | Units, field formatting, summary calculations, and thresholds |
| Navigation | Links to searches or dashboards |

Keep unknown fields and unresolved references visible in the inventory.
Record missing dependencies before assessing the affected visualization's compatibility.
