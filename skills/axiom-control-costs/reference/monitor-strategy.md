# Cost monitors

Select cost conditions here.
Use [Axiom alerting](../../axiom-alerting/SKILL.md) for monitor configuration,
notification destinations, writes, and readback.

Read [Audit logs](https://axiom.co/docs/reference/audit-log) and
[Optimize usage](https://axiom.co/docs/reference/optimize-usage)
for usage events and units.

## Select conditions

| Monitor | Measurement | Condition to establish |
| --- | --- | --- |
| Total ingest guard | Ingest over a defined period | Usage exceeds the matching contract or an agreed growth limit |
| Dataset ingest change | Hourly ingest grouped by dataset | A dataset's ingest departs from its established baseline |
| Dataset query-work change | Hourly billable query work grouped by dataset | A dataset's query work departs from its established baseline |

Choose the conditions requested by the user.
Reuse an existing tested query when it measures the intended condition.

Use a Threshold monitor for an explicit limit or a custom calculated statistic.
Use an AnomalyDetection monitor when its documented evaluation fits the question.
These methods have different behavior.

## Define the measurement

1. Match contract and usage units and periods.
2. Define the current and baseline windows explicitly.
3. Keep comparison windows separate unless overlap is intentional.
4. Establish coverage and handle incomplete time buckets.
5. For per-dataset threshold alerts, retain the dataset grouping in the final aggregation.
6. Distinguish observed hours from hours that breach the condition.
7. Define missing-data behavior separately from zero usage.

Follow [Threshold monitors](https://axiom.co/docs/monitor-data/threshold-monitors),
[Anomaly monitors](https://axiom.co/docs/monitor-data/anomaly-monitors), and
[Configure monitors](https://axiom.co/docs/monitor-data/configure-monitors)
for evaluation and notification behavior.

## Test before saving

Test a normal period and an incident or representative breach period.
Check grouping, units, baseline coverage, and missing-data behavior.

For a persistence condition, demonstrate that the query or evaluation settings
require the intended number of breaches.
A minimum observation count alone does not establish persistence.

Inspect saved definitions and available monitor runs.
Report when the intended behavior remains unverified.
