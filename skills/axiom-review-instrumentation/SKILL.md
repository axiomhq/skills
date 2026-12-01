---
name: axiom-review-instrumentation
description: Decide whether a pull request or local changeset warrants an instrumentation review for Axiom.
---

# Review instrumentation

Decide whether the changed behavior needs its instrumentation assessed.
Make this gate decision from repository evidence before querying Axiom.

Read the diff and enough surrounding code to understand its effect. Commit types,
PR descriptions, and file extensions provide hints; the actual change determines
the decision. Evaluate configuration, dependency, build, and deployment changes too.

| Changed behavior | Question for the review |
| --- | --- |
| Operation, failure path, retry, or fallback | Can the outcome and relevant failure be observed? |
| Dependency, queue, or background job | Can delays, failures, and stalled work be detected and explained? |
| Performance, concurrency, or resource use | Which existing signals demonstrate the effect under comparable conditions? |
| Instrumentation, propagation, collection, or export | Do signals remain correct, connected, and usable in Axiom? |

When narrowing the review questions for a runtime change, read
[signal selection](reference/signals.md) and consider only the relevant rows.

Return `review` when the change affects one of these areas. Existing telemetry may
already be sufficient; the review can end without recommendations. A refactor does
not automatically require benchmarks or new telemetry.

Return `skip` when the change has no effect on runtime behavior or telemetry, such
as prose, ordinary comments, formatting, or a code move that preserves behavior
and instrumentation. Inspect mixed changes together; a `docs` label does not
exclude a runtime configuration change.

Return `needs_context` when missing or truncated evidence prevents this decision.
Name the missing evidence. If the visible change already establishes a reason to
review, return `review`.

Return brief JSON:

```graphql
type ReturnFormat = {
  decision: "skip" | "review" | "needs_context";
  reason: string;
}
```
