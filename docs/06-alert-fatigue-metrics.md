# 6. Alert fatigue metrics

An audit counts and classifies alerts. These metrics say whether the alerts are any good. Review them month over month.

| Metric | Healthy target | What a bad value means |
|---|---|---|
| Pages per on-call engineer per week | **< 10** | Too many phone-tier alerts, or thresholds too tight |
| % of pages that were actionable | **> 80%** | Noise: tune, downgrade to Slack, or delete |
| MTTA (P0/P1) | Within the [tier target](02-severity-channels-and-targets.md) | Paging setup or roster is broken |
| MTTR (P0/P1) | Within the tier target | Runbook, access or ownership gaps |
| % of alerts that auto-resolve before acknowledgement | **< 20%** | Flapping: add a hold or widen the window |
| % of phone pages from the traffic tier | **Low** | Traffic alerts should mostly go to Slack |
| Alerts without an owner or runbook | **0%** | Not ready to page |

> **Suggested defaults, tune per org.**

## Monthly review

1. Pull every page from the last month.
2. Mark each one actionable or not.
3. For the 5 noisiest alerts, decide: **tune, downgrade, merge or delete**.
4. Chart the metrics above so the trend is visible to leadership.
