# 4. Alert quality rules

An alert ships only when it passes all of these. Use [the review checklist](../templates/alert-review-checklist.md) in pull requests.

| Rule | Why |
|---|---|
| **Has an owner** (team label) | Somebody must be woken up, and it must be the right somebody |
| **Has a tier and a severity label** | Routing and escalation are decided by labels, never by hand |
| **Is actionable** | If the responder cannot act, it is a dashboard, not an alert |
| **Has a runbook link** | The first five minutes should not be spent searching |
| **Has a pending period** | One bad scrape must not wake anyone |
| **Describes impact in plain language** | "Orders are failing to confirm", not "metric X > 0.05" |
| **Is tested** | Fired at least once through a test or shadow route before it pages |
| **Resolves on its own** | An alert that never clears trains people to ignore it |

## Anti-patterns

- **Cause alerts that page.** High CPU, memory or pod restarts on their own rarely need a human at 3 am. Alert on the symptom; show the cause on the dashboard.
- **One alert per pod or per gateway.** Aggregate first (`count by`, `sum by`) so one incident is one page.
- **Severity in the name.** `payments-critical-down` cannot be downgraded without a rename. Put severity in a label.
- **Copy-paste thresholds.** Every threshold should trace back to a backtest or an SLO.
