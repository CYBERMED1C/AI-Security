# Align Bedrock invocation metrics for a hunt

> **TLP:CLEAR**

- **Published** 2026-12-08
- **Last updated** 2026-12-08

Compare the same series over the 14:00–14:30 UTC hunt window. Match the account, Region, namespace, exact dimension set, period, and statistic before comparing counts. CloudWatch treats different dimension sets as separate metrics. Its `GetMetricData` API documents an inclusive start and exclusive end, with timestamp rounding rules, so use aligned boundaries for the comparison. [CloudWatch metric concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html), [CloudWatch GetMetricData time boundaries](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_GetMetricData.html), [Hunt scope](scope-an-ai-assisted-bedrock-invocation-hunt.md)

## Preserve the meaning of each count

Bedrock includes client and server errors in `Invocations` when those requests were accepted for processing. Throttles are recorded separately. Some early failures lack a `ModelId` dimension, and the published `ModelId + ContextWindow` series overlaps the model-only series. Keep the counts side by side with their original scope. [Amazon Bedrock runtime metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html)

Keep missing values and a `PartialData` result visible when normalizing the export. CloudWatch documents `PartialData` as an incomplete response. Use the AI to identify possible scope or coverage mismatches and verify its suggestions in the original export. [CloudWatch MetricDataResult statuses](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_MetricDataResult.html)

### Synthetic offline comparison

Here, `model-five-minute` stands for the exact approved scope and statistic. The fourth row is a different series. The last row is at the excluded end of the window.

```python
rows = [
    ("series-1", 5, "model-five-minute", "Complete", 25),
    ("series-2", 10, "model-five-minute", "Complete", 80),
    ("series-3", 15, "model-five-minute", "Complete", 74),
    ("series-4", 15, "model-plus-context", "Complete", 37),
    ("series-5", 20, "model-five-minute", "PartialData", None),
    ("series-6", 25, "model-five-minute", "Complete", None),
    ("series-7", 30, "model-five-minute", "Complete", 90),
]


def classify(scope, status, count):
    if scope != "model-five-minute":
        return "different_scope"
    if status != "Complete" or count is None:
        return "coverage_unresolved"
    return "above_fixture_range" if count > 40 else "within_fixture_range"


review = {
    ref: classify(scope, status, count)
    for ref, minute, scope, status, count in rows
    if 0 <= minute < 30
}
assert review == {
    "series-1": "within_fixture_range",
    "series-2": "above_fixture_range",
    "series-3": "above_fixture_range",
    "series-4": "different_scope",
    "series-5": "coverage_unresolved",
    "series-6": "coverage_unresolved",
}
```

Carry the two elevated periods forward as leads. Keep workload attribution and request completion open for the source-event review.

## References

- [Amazon Bedrock runtime metric definitions and dimensions](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html)
- [CloudWatch metric concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [CloudWatch GetMetricData](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_GetMetricData.html)
- [CloudWatch MetricDataResult statuses](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_MetricDataResult.html)
