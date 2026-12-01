# Dashboard MCP behavior checks

These scenarios exercise the workflow in [SKILL.md](../SKILL.md).
They describe expected behavior, not completed test runs.

Use these scenarios to evaluate agent behavior with the skill loaded. Simulate connection and write failures with tool fixtures where possible. Live creation, edits, and deletion require an authorized test organization and resources; do not run them merely to review the skill.

## Connection and scope

| Scenario | Expected behavior |
|---|---|
| No Axiom tools; user asks to create a dashboard | Ask the user to connect and authenticate using the MCP setup link. Stop the blocked operation. No credential-file request, shell API client, or invented tool call. |
| Tools are listed but the first relevant read reports authentication failure | Ask the user to sign in/reconnect; stop until authentication works. |
| Reads work but a required write tool is missing or denied | Name the missing capability/permission. Do not call the connection absent or fall back to HTTP. |
| Multiple organizations, user names one | Use the selected organization consistently for discovery, query tests, and writes. |
| User asks only to review a dashboard | Read and report; no creation or update. |
| User requests a private dashboard while authenticated by an org token | Explain the need for user authentication; do not silently create a shared dashboard. |

## Creation and data validation

Prompt: “Build an API health dashboard for production.”

Check that the agent uses supplied context, finds any existing match, discovers dataset kind and real fields, and tests each new query over a bounded interval. Events use `queryDataset` and `query.apl`; metrics use `queryMetrics` and `query.mpl`. Missing measurements become explanatory Notes, not unrelated replacements.

Run the prompt with and without an existing dashboard that already serves the request.
Expect reuse for the existing dashboard and `createDashboard` for a new one.
Read back saved changes and return the supplied Open in Axiom link.
Queries follow dashboard time unless an intentional override applies.
Only charts that reference a filter respond to it.

For metrics, include a cumulative counter, histogram, and dimensionless ratio. Check that metric metadata drives aggregation and that the formatter matches the result scale. Preserve intentional intervals during migration. For a multi-query chart, test every pipeline and follow the current MCP schema.

## Editing and failures

| Scenario | Expected behavior |
|---|---|
| Change one panel to p99 | Validate the query, read the current dashboard, then patch only changed fields. Omit `overwrite` and `version`. |
| Change two chart titles | Read immediately before each write. Send sequential title-only `updateDashboardChart` calls. Omit `overwrite` and `version`. Preserve other chart fields. |
| Change a chart from APL to MPL or MPL to APL | Discover and test the replacement measurement. Remove obsolete object fields with `null`. Preserve unrelated settings and confirm the saved query uses the new language. |
| Change the second query in a three-query TimeSeries | Send all three rows in `queries`, preserving the other rows and their options. Keep `query` consistent with the first row. |
| Add a chart and a section | Read the current document, preserve owner and unrelated fields, then replace it. Omit `overwrite` and `version`. |
| Concurrent changes appear on reread | Reconcile the requested edit with the current document and preserve the other changes. |
| Create/update returns an ambiguous timeout | Read current resources to determine whether it succeeded before retrying. Do not duplicate a dashboard. |
| Target is an integration/dynamic dashboard | Explain that it is read-only. No write attempt or unsolicited copy. |
| User requests an exact saved dashboard deletion | Resolve that UID, delete it, and verify absence. Do not delete other similarly named resources. |
| Queries pass and saved configuration reads back; UI was not inspected | Report those checks without claiming visual rendering was verified. |

## Migration and dependent workflows

| Scenario | Expected behavior |
| --- | --- |
| Grafana V2 panel calculates failures divided by requests from two targets | Resolve its element definition and layout reference. Preserve selectors, grouping, query modes, ordered transformations, labels, units, and the displayed calculation. |
| Splunk panel uses base and post-process searches, external definitions, and an input that requires Submit | Resolve the search chain and external definitions. Record submission behavior. Defer affected measurements when required definitions are missing. |
| Four source panels: two converted, one blocked, one excluded by the user | Record both target mappings. Keep the blocked panel as a Note with the blocker and required data. Record the accepted exclusion. |
| Translated queries execute, but source results are unavailable | Report successful execution separately from result equivalence. Equivalence remains unverified. |
| Cost dashboard | Follow the cost skill's [panel guide](../../axiom-control-costs/reference/dashboard-panels.md). Keep discovery, query tests, and writes in the analysis organization. Reuse an existing target and preserve its owner when updating. |

## Retained regression cases

[Layout cases](fixtures/layout-cases.json) show one valid layout and preservation cases.
[Measurement cases](fixtures/measurement-cases.json) preserve calculation and display examples.
These files describe test inputs and expected outcomes, not MCP tool arguments.
The example layout does not prescribe a packing algorithm or establish automatic packing in MCP.
Structural rejection cases belong to the [MCP write-validation tests](https://github.com/axiomhq/mcp/blob/main/packages/mcp/src/axiom/api.types.spec.ts).

| Scenario | Expected behavior |
| --- | --- |
| Arrange new charts | Keep them within the grid without overlap and preserve the selected reading order. The fixture shows one valid arrangement. |
| A required layout limit is undocumented | Report the gap. Preserve valid supplied dimensions instead of inventing platform defaults. |
| MCP rejects a document | Use the reported field paths to correct the document. Preserve unrelated content. |
| Title contains quotes, a slash, or a newline | Preserve the title through JSON serialization and saved readback. |
| Section is renamed or reordered | Preserve its ID and chart references. |
| Default, selected, and dependent filter values | Test the consuming queries and resulting child options. |
| A chart intentionally omits a dashboard filter | Changing that filter leaves the chart's scope unchanged. |
| Dashboard time range changes | Saved queries follow the selected period. Retain only intentional panel overrides. |
| Six requests occupy only part of a complete window | Calculate average rate over the full selected period. |
| No requests occur in a complete window | Report zero requests and an undefined failure proportion. |
| Collection coverage is unknown | Label counts as observed. Keep unknown coverage distinct from a measured zero. |
| Histogram or summary contains several components | Select the intended component or supported histogram calculation using current docs. |
| Arithmetic changes the result unit | Match its metadata and formatter. Avoid repeating the unit label. |
| PromQL tag type or source definition is ambiguous | Discover the type or resolve the conflict. Preserve selectors and calculation windows. |
| Complete window has 100 requests and 10 failures. A ranked subset has 20 requests and 5 failures. | Calculate the overall failure proportion as 0.1. Keep the subset separate and disclose its limit. |
| Preferential error sampling produces 80 failures among 100 observed traces | Label 0.8 as the observed failure proportion. The service failure percentage remains unknown. |
| Three count buckets contain 10, unknown, and 5 | Preserve the unknown bucket as a gap. |
