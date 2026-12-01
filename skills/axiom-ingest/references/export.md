# Export

Use this reference to configure event delivery and verify ingestion.
Follow current Axiom docs for delivery requirements.

1. Identify the destination dataset and its edge deployment. Inspect the selected sender’s active configuration.

2. Read the matching guides below. Match each connection’s protocol, endpoint and authentication to its sender and receiver.

3. Configure the selected route using existing credential references. Follow the sender’s guidance for batching, buffering, retries and lifecycle handling.

4. Query identifiable events from the actual source over their occurrence time range. Compare timestamps and required fields with the source. Inspect available delivery responses and logs for rejected events or dropped fields. For imports, reconcile event counts with the source.

## References

| Read when | Source |
| --- | --- |
| Selecting or creating the destination dataset | [Datasets](https://axiom.co/docs/reference/datasets) |
| Configuring the selected sender | Select the matching guide from [Methods for sending data](https://axiom.co/docs/send-data/methods). |
| Selecting the ingestion domain | [Edge deployments](https://axiom.co/docs/reference/edge-deployments) |
| Configuring ingestion access | [API tokens](https://axiom.co/docs/reference/tokens#api-tokens) |
| Configuring batching, buffering, retries or shutdown | The sender’s version-specific documentation and [event ingest limits](https://axiom.co/docs/reference/limits#limits-on-ingested-data) |
| Importing historical events | [Performance guidance](https://axiom.co/docs/reference/performance) |
| Investigating rejected events or dropped fields | The sender’s delivery documentation, [native ingest response](https://axiom.co/docs/restapi/endpoints/ingestToDataset), and [Events](events.md) |
| Querying delivered events | [MCP query tools](https://axiom.co/docs/console/intelligence/mcp-server/tools#query) |

## Example

Vector collects JSON logs from Acme’s checkout service in a test deployment.
The logs preserve occurrence time and numeric `duration_ms` values.
The team wants to send them to an existing Axiom dataset.

| Step | Checkout example |
| --- | --- |
| 1. Identify | Locate Vector’s active configuration and the destination dataset’s edge deployment. |
| 2. Read | Follow the [Vector guide](https://axiom.co/docs/send-data/vector), edge deployment guidance and token documentation. |
| 3. Configure | Configure Vector’s Axiom sink for the selected dataset and edge deployment. Reuse the deployment’s secret reference. |
| 4. Verify | Trigger a checkout request in the test deployment. Find its log in Axiom and compare `_time` and `duration_ms`. Inspect Vector’s delivery logs for errors. |
