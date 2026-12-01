---
name: axiom-ingest
description: Send non-OpenTelemetry logs and events to Axiom. Use when importing event files or configuring ongoing event delivery.
---

# Axiom ingest

Use this skill to send logs and events to Axiom.
Follow current Axiom docs for the selected source and delivery method.

For OpenTelemetry data, use `otel-instrumentation` for implementation and `otel-semantic-conventions` for attributes and convention versions.

Read the relevant references in the order listed.

## References

| Reference | Read when |
| --- | --- |
| [Sources](references/sources.md) | Identifying the source or selecting a delivery method. |
| [Events](references/events.md) | Selecting event formats, mapping timestamps or handling field types and schema restrictions. |
| [Export](references/export.md) | Configuring or verifying event delivery. |
| [OTel instrumentation](../otel-instrumentation/SKILL.md) | Implementing OpenTelemetry instrumentation or configuring OTLP delivery. |
| [OTel semantic conventions](../otel-semantic-conventions/SKILL.md) | Selecting OpenTelemetry attributes or convention versions. |

## Related

If a new organization is needed, use [axiom-create-org](../axiom-create-org/SKILL.md).
