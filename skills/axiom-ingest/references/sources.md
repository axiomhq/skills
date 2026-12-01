# Sources

Use this reference to identify event sources and select a delivery method.
Follow current Axiom docs for the source and deployment.

1. Identify the source, deployment and installed versions. For ongoing delivery, trace how the requested events reach the existing logger, collector or platform integration.

2. Read the matching guides below. Prefer guidance for the active framework or integration over generic SDK examples. Match instructions to the project’s runtime and dependency versions. Before adding dependencies, verify published releases and compatibility with the project.

3. Reuse the existing route when it supports the requested events. If a new route is needed, select a supported method from the matching guide.

## References

| Read when | Source |
| --- | --- |
| Selecting an SDK, logger, collector or platform integration | Select the matching guide from [Methods for sending data](https://axiom.co/docs/send-data/methods). |
| Selecting a collection architecture | [Reference architectures](https://axiom.co/docs/send-data/reference-architectures) |
| Sending events through HTTP or importing files | [Ingest API](https://axiom.co/docs/restapi/ingest), [CLI ingestion](https://axiom.co/docs/reference/cli#ingestion), or [Console import](https://axiom.co/docs/reference/datasets#import-data) |
| Preparing event formats, timestamps or field types | [Events](events.md) |
| Configuring the selected delivery route | [Export](export.md) |
| Sending OpenTelemetry data | [OTel instrumentation](../../otel-instrumentation/SKILL.md) |

## Example

Acme’s checkout service writes JSON logs to stdout through Winston.
Vector already collects the container output.
The team wants to send these logs to Axiom.

| Step | Checkout example |
| --- | --- |
| 1. Identify | Trace checkout’s Winston output to the deployed Vector configuration. |
| 2. Read | Follow the [Vector guide](https://axiom.co/docs/send-data/vector) and the installed version’s documentation. |
| 3. Select | Reuse Vector’s collection setup. Continue with Events to prepare the records, then Export to configure delivery. |
