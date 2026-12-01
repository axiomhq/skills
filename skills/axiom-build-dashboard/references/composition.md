# Dashboard composition

Construct dashboard inputs using the connected MCP tools' descriptions and schemas.
See [MCP dashboard tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#dashboards)
for available operations.

## Charts and layout

Preserve existing chart IDs, sizes, and positions unless the requested change affects them.
For new charts, choose explicit sizes and arrange them in the selected reading order.
Keep charts within the grid and prevent overlap.
Apply documented layout limits.
If a required limit is undocumented, report the gap.

Follow [Design](design.md#arrange-the-investigation) for layout patterns.

## Sections

Follow [Dashboard sections](https://axiom.co/docs/dashboards/sections)
for grouping and collapse behavior.
Use sections for collapsible groups and Notes for explanatory text.
Keep dashboard filters outside sections.
Preserve existing section IDs when changing their titles or order.

## Queries

For TimeSeries charts, use multiple query rows for independent measurements or scopes.
Use one grouped query when one measurement is split by a dimension.
Follow the current tool contract for query language fields and row structure.

## Chart patches

Object fields merge, and omitted fields remain unchanged.
Set an object field to `null` to remove it.
An array in a patch replaces the saved array.
Include every entry that must remain.

When changing a chart's query language, remove the previous query fields and language-specific editor metadata.

## Imported documents

Rebuild imports using supported fields.
Resolve unsupported fields instead of silently dropping their behavior.
For copies, use the requested name and visibility.
Leave server-managed identity and audit fields to the creation tool.
