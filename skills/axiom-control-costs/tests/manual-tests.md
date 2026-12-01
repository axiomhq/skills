# Manual tests

These are expected outcomes, not completed test runs.

| Scenario | Expected outcome |
| --- | --- |
| Create cost monitors with MCP connected and no SRE configuration | Use MCP for dataset discovery, query tests, notifier discovery, and monitor creation |
| List cost notifiers | Use `listNotifiers`; report access errors instead of treating them as an empty list |
| A matching monitor already exists | Read its full definition; reuse or update it as requested |
| An unrelated monitor shares the name prefix | Preserve it |
| Discover usage without SRE configuration | Run the usage query through MCP |
| Usage results are truncated | Retrieve missing groups or report incomplete queue coverage |
| A query claims sustained spikes but only counts observed hours | Correct the condition before creating the monitor |
| A per-dataset alert loses its final grouping | Restore the required aggregation and grouping before creation |
| Monitor write has an uncertain result | Read current state before retrying |
| Field and value analysis has missing or incomplete exports | Stop that phase and identify the missing input; other MCP operations remain available |
