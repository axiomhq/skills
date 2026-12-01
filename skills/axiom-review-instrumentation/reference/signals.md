# Signal selection

Start with the question raised by the change. Select signals that help detect a
problem, locate it, or explain it. The tables are candidates, not a checklist of
telemetry every service must emit.

| Purpose | Useful starting point |
| --- | --- |
| Detect | Rates, failure ratios, duration distributions, backlog, or saturation. |
| Locate | Spans connecting the operation, dependencies, and asynchronous work. |
| Explain | Structured outcomes, error categories, and diagnostic logs correlated with the operation. |

## Candidate signals

| Changed area | Signals to consider |
| --- | --- |
| Request or business workflow | Volume, duration, and logical success/failure. A successful HTTP response can still represent a failed business operation. |
| Dependency, retry, or fallback | Dependency duration, timeout/throttle outcomes, attempts, exhaustion, and final result. Preserve visibility of recovered attempts without marking a successful enclosing operation failed. |
| Queue or background worker | Accepted/completed/failed work, processing and queue-wait duration, backlog, oldest pending age, and dead-letter outcomes. Connect producer and consumer context. |
| Scheduled work or data freshness | Expected runs, last successful completion, input/output counts, processing lag, and missed deadlines. Establish demand or an expected cadence before treating age as failure. |
| Authentication or edge routing | Safe outcome and reason categories, failed handshake stage, routing/fallback result, and credential-expiry or rotation state when observable. |
| Concurrency, capacity, or performance | Throughput, latency distribution, inflight work, pool/queue saturation, rejections, and relevant CPU/memory use. Compare under similar load. |
| Stream or long-lived connection | Connection/start/close outcomes, active work, duration, failed stage, and termination reason. |
| Release, configuration, or feature flag | Service/version/environment and relevant rollout or configuration context to separate affected executions. Reuse deployment annotations when available. |
| Telemetry pipeline | Accepted/rejected/dropped data, export failures, buffering, and shutdown delivery at the SDK, collector, or platform that owns them. |

## Choose the smallest useful change

- Inspect existing instrumentation, wrappers, and available telemetry first.
  An installed library is a lead, not proof that its signals are emitted.
  Reuse or enrich a working signal when it already answers the question.
- Prefer applicable OpenTelemetry conventions. Choose a counter for event totals,
  a histogram for duration/size distributions, and a gauge or up/down counter for
  current state according to how it is measured. Verify units and temporality.
- Keep metric dimensions bounded, such as operation, dependency, and outcome.
  Keep trace/span IDs out of metric dimensions. Select safe diagnostic fields;
  exclude credentials, personal data, and raw payloads.
- Check sampling and delivery before relying on counts or failure rates.
  A small set of traces does not establish complete detection coverage.
- Assign each gap to the component that can observe it: application, library,
  collector, or platform. A collector cannot reconstruct a business outcome
  that the application never emitted.
- For each selected signal, name the question, existing evidence, and the
  operation or failure to exercise to verify it. Missing evidence stays unknown.

Use the [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
for applicable names and definitions. Use [Axiom correlations](https://axiom.co/docs/query-data/correlations)
to navigate the related datasets once the service and environment are resolved.
