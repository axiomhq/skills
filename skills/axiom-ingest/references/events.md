# Events

Use this reference to prepare event formats, timestamps and fields.
Follow current Axiom docs for ingestion requirements.

1. Inspect representative events from the selected source. Identify the format, event timestamp, field names and value types.

2. Read the selected source guide and relevant references below. For an existing dataset, inspect its fields, map fields and schema restrictions.

3. Prepare events through the selected sender. Preserve field meaning and occurrence time. Resolve format, timestamp or schema conflicts before ingestion.

## References

| Read when | Source |
| --- | --- |
| Encoding native ingest payloads | [Ingest API](https://axiom.co/docs/restapi/ingest) |
| Mapping event timestamps | [Timestamp requirements](https://axiom.co/docs/reference/limits#requirements-for-timestamp-field) and the selected sender’s guide |
| Handling field names and values | [Reserved field names](https://axiom.co/docs/reference/limits#reserved-field-names) and [ingest limits](https://axiom.co/docs/reference/limits#limits-on-ingested-data) |
| Assessing destination schema restrictions | [Dataset schema locking](https://axiom.co/docs/reference/datasets#lock-dataset-schema) and [dataset field limits](https://axiom.co/docs/reference/limits#restrictions-on-datasets-and-fields) |
| Handling objects with unpredictable keys | [Map fields](https://axiom.co/docs/apl/data-types/map-fields) |
| Selecting recognizable log level fields | [Log level detection](https://axiom.co/docs/reference/limits#requirements-for-log-level-fields) |
| Configuring delivery and verifying ingestion | [Export](export.md) |

## Example

Acme’s checkout service writes JSON logs that Vector collects.
Each log contains an ISO 8601 `timestamp` and a numeric `duration_ms`.
The team wants to preserve these values in an existing Axiom dataset.

| Step | Checkout example |
| --- | --- |
| 1. Inspect | Inspect a checkout log and the event that Vector produces. Identify any changes to timestamps or value types. |
| 2. Read | Read the timestamp and schema guides. Inspect the destination’s fields, map fields and schema restrictions. |
| 3. Prepare | Use Vector’s documented timestamp mapping for `_time` and keep `duration_ms` numeric. Continue with Export to verify delivery. |
