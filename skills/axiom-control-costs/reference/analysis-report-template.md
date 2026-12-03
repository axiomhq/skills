# Cost Analysis Report Template

Use this template when presenting findings from the axiom-control-costs workflow.

---

## Cost Analysis Report: [Deployment Name]

**Date:** [YYYY-MM-DD]  
**Analyst:** [Name]  

| Scope | Assessed coverage |
| --- | --- |
| Organization and deployment | [Selected scope] |
| Usage data | [Dataset, period, and gaps] |
| Query history | [Dataset, period, query types, and gaps] |
| Query parsing | [Parsed and unparsed query counts] |
| Dataset review | [Assessed/required queue counts, omissions, and reasons] |

---

### Executive Summary

Use [Dashboard panels](dashboard-panels.md) for measurement definitions.
State any requested measurements that remain unavailable.

Include monetary rows only when verified pricing and billing assumptions are available.
State the pricing basis and period for each monetary estimate.

| Metric | Value |
|--------|-------|
| Daily Ingest (avg) | X TB/day |
| Daily Ingest (p95) | X TB/day |
| Contract Limit | [Amount, unit, and period, if supplied] |
| Over/Under Contract | +X% / -X% |
| Estimated Cost for [Billing Period] | $X |
| Potential Ingest Reduction | X TB/day (X%) |
| Potential Monetary Savings for [Billing Period] | $X |

**Key Finding:** [One sentence summary of the biggest opportunity]

---

### Top Datasets by Ingest

| Rank | Dataset | Ingest (TB) | % of Total | Work/GB | Recommendation |
|------|---------|-----------------|------------|---------|--------|
| 1 | dataset-a | X | X% | X | [Recommendation] |
| 2 | dataset-b | X | X% | X | [Recommendation] |
| 3 | dataset-c | X | X% | X | [Recommendation] |

Interpret Work/GB using the [panel guide](dashboard-panels.md#workgb-metric).

---

### Candidates for Review

Datasets with high ingest and low recorded query work in the assessed period:

| Dataset | Ingest (GB) | Query Cost (GB·ms) | Work/GB | Recommendation |
|---------|-------------|-------------------|---------|----------------|
| dataset-x | X | X | X | [Action] |

Estimated ingest reduction: X TB/day (X%), based on [method and assumptions].

---

### Field-Level Analysis: [Dataset Name]

#### Columns Without Observed References

Found X columns without references in the assessed history, out of Y inspected columns.

State how the schema was inspected, including sampling or discovery limits.

Columns without observed references:
1. `field.name.a`
2. `field.name.b`
3. `field.name.c`

Recommendation: [Proposed change supported by coverage and retention requirements.]

#### High-Volume Values Without Explicit Literal Targeting

For field `[field_name]`:

| Value | Est. Events/Day | Explicitly Targeted? | Recommendation |
|-------|-----------------|----------|----------------|
| value-a | X M | No | [Recommendation] |
| value-b | X M | No | [Recommendation] |
| value-c | X M | Yes | [Recommendation] |

Other predicates, groupings, and unfiltered queries can still use these values.

Estimated ingest reduction: X GB/day, based on [sample period, method, and assumptions].

---

### Week-over-Week Changes

| Dataset | Last Week (GB) | This Week (GB) | Δ GB | Δ % | Cause |
|---------|----------------|----------------|------|-----|-------|
| dataset-a | X | X | +X | +X% | [Investigation result] |

---

### Recommendations Summary

| Dataset or field | Proposed change | Evidence | Estimated reduction and basis |
| --- | --- | --- | --- |
| [Scope] | [Proposal] | [Supporting findings] | [Value, unit, period, and assumptions] |

---

### Glidepath to Contract

Include this section when a contract reduction plan is requested.
If projected usage meets the matching contract limit, state that no contract-driven reduction is needed.
Use agreed dates and targets. Label proposed dates and targets as proposals.

| Date or period | Usage target | Basis |
| --- | --- | --- |
| Current | [Measured value and unit/period] | [Covered usage period] |
| [Agreed or proposed date] | [Target and unit/period] | [Target basis] |

---

### Appendix: Queries Used

<details>
<summary>Click to expand</summary>

**Top datasets by ingest:**
```apl
['audit-dataset'] | where action == 'usageCalculated' ...
```
[View in Axiom](link)

**Review candidates:**
```apl
...
```
[View in Axiom](link)

</details>
