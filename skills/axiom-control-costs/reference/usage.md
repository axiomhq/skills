# Usage

Read [Audit logs](https://axiom.co/docs/reference/audit-log) and
[Optimize usage](https://axiom.co/docs/reference/optimize-usage)
for usage events and units.

## Establish coverage

1. Discover the audit dataset and inspect its fields.
2. Select an explicit assessment period.
3. Establish the available history and any collection gaps.
4. Run usage queries through `queryDataset`.

Use [Dashboard panels](dashboard-panels.md) for measurement definitions.
Keep ingest totals, billable query work, and query execution counts distinct.
Use [Analysis workflow](analysis-workflow.md) when preparing query plans or analyzing exported results.

## Measure usage

Adapt this query to the discovered dataset and fields.
Set the assessment period through the tool's time bounds.

```apl
['<audit-dataset>']
| where action == 'usageCalculated'
| summarize
    ingest_bytes = sum(toreal(['properties.hourly_ingest_bytes'])),
    query_gbms = sum(toreal(['properties.hourly_billable_query_gbms']))
  by dataset = tostring(['properties.dataset'])
| order by ingest_bytes desc
```

Calculate each dataset's ingest share from the full assessed population.
If results are truncated, retrieve the missing groups before declaring complete coverage.

## Build the review queue

The local baseline helper ranks datasets with more than 10 GB of ingest.
Treat this as the default queue heuristic. Include explicitly requested datasets even when the default queue excludes them.

Use these priorities for eligible datasets:

| Priority | Condition |
| --- | --- |
| P0 | Top three datasets by ingest, or more than 10% of total ingest |
| P1 | No recorded query work |
| P2 | Recorded query work per ingested GB below 100 |
| P3 | Other datasets in the top ten by ingest |

These priorities identify review candidates, not data that can be discarded.

For eligible datasets, the minimum review set includes every P0 and P1 dataset and the top five by ingest.
Record the required dataset names before starting field analysis.
Report any omitted datasets and the reason.

If ingest is zero, leave Work/GB undefined.
Use raw query-work values when identifying zero recorded work.
