---
name: axiom-alerting
description: Configure Axiom monitors and notifiers through MCP. Use when creating alerts, changing notification routing, or investigating monitor behavior.
---

# Axiom alerting

Use the connected Axiom MCP tools for all Axiom access. If they are unavailable, ask the user to connect the Axiom MCP server before continuing.

1. Identify the requested alert condition, organization, data, and notification destination. Inspect existing monitors with `checkMonitors` and `getMonitor`, and destinations with `listNotifiers`.

2. Read the relevant guides below with `readAxiomDoc`. Use `searchAxiomDocs` for guidance the table does not cover. Follow the connected tools' descriptions and input schemas for supported operations and request fields.

3. Before saving a monitor, check the parts you're creating or changing.

   - **Query and evaluation.** Inspect the dataset's fields or metrics. Run the proposed query over an explicit recent window with `queryDataset` or `queryMetrics`. Check that field paths, filters, and units match the intended signal. If you get zero or no results, inspect recent data without the filter or try a known active period. Report any gaps that prevent verification.
   - **Threshold.** When choosing a fixed threshold, compare historical results using the monitor's window and grouping. Include typical days and busy periods. Check how often the proposed rule would have fired and whether it catches known incidents. If history is too sparse, say so and ask for a limit instead of guessing.
   - **Alert text.** Use `messageTemplate` to explain in plain language what happened, the observed value and units, what's normal, and the trigger condition including the time window. Use live values from the template and only cite a normal range supported by the data. For event alerts, describe the matching event.
   - **Recovery text.** When the monitor sends resolution notifications, use `.Action` to give the closed alert its own wording. Say what cleared and include the current value when available.

4. Apply the requested change through MCP. Build monitor updates from the current definition and reuse a suitable notifier. To reroute one monitor, attach a different notifier. Before changing or deleting a shared notifier, inspect its attached monitors and confirm the intended scope. For channels that require Console setup, follow the link or page from the notifier tool. The user enters credentials and saves there. Wait for that confirmation, then use `listNotifiers` to find the saved notifier before attaching it.

If a write fails without a clear result, read the current state before retrying.

5. Verify the resulting configuration with the read tools. Use `getMonitorHistory` with `kind: "run"` over an explicit time range to inspect available runs. Report the saved state, observed behavior, and anything that still needs verification.

## References

| Read when | Source |
| --- | --- |
| Connecting or authorizing MCP | [Axiom MCP Server](https://axiom.co/docs/console/intelligence/mcp-server) |
| Selecting operations for monitors and notifiers | [MCP monitor and notifier tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#monitors-and-notifiers) |
| Discovering data or testing a query | [Dataset tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#datasets), [APL query tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#query), and [metrics tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#metrics) |
| Alerting when a value crosses a fixed threshold | [Threshold monitors](https://axiom.co/docs/monitor-data/threshold-monitors) |
| Sending notifications for matching events | [Match monitors](https://axiom.co/docs/monitor-data/match-monitors) |
| Detecting new values or choosing learning and lookback settings | [New values monitors](https://axiom.co/docs/monitor-data/new-values-monitors) |
| Detecting deviations from recent behavior | [Anomaly monitors](https://axiom.co/docs/monitor-data/anomaly-monitors) |
| Handling delayed data or changing notification settings | [Evaluation delay](https://axiom.co/docs/monitor-data/configure-monitors#data-that-arrives-late) and [notification settings](https://axiom.co/docs/monitor-data/configure-monitors#notification-settings) |
| Distinguishing open and closed alerts | [Custom webhook examples using `.Action`](https://axiom.co/docs/monitor-data/custom-webhook-notifier#examples) |
| Configuring a notification channel | Select the matching channel guide from [Notifiers](https://axiom.co/docs/monitor-data/notifiers-overview). |
| Disabling, enabling, or deleting resources | [Configure monitors](https://axiom.co/docs/monitor-data/configure-monitors) and [configure notifiers](https://axiom.co/docs/monitor-data/configure-notifiers) |
| Investigating monitor runs or notification failures | [Monitor status and history](https://axiom.co/docs/monitor-data/view-monitor-status) |

## Example

Acme's checkout service already has an error-count monitor. The team wants fewer false alarms and clearer notifications.

| Step | Checkout example |
| --- | --- |
| 1. Identify | Read the current monitor, query, and attached notifier. |
| 2. Read | Consult the threshold guide and the `updateMonitor` schema for evaluation settings. |
| 3. Test | Compare five-minute counts across typical days, peak traffic, and a known outage. Suppose counts are usually 0–5, peak at 8 on healthy days, and reach 24 during the outage. |
| 4. Apply | Set the alert to fire above 10 errors in five minutes and update the message. Keep the existing notifier. |
| 5. Verify | Read back the saved settings and inspect available runs. If there are no runs since the change, report that behavior is still unverified. |

The resulting notifications could read as follows.

- **Open** — Checkout returned 24 server errors in five minutes. Usually we see 0–5. This alert fires above 10 errors in five minutes.
- **Closed** — Checkout is back below the alert threshold with 3 server errors in the last five minutes.
