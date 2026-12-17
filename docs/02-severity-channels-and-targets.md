# 2. Severity, channels and response targets

The core of the framework: one table that says, for each tier, how the alert reaches people and how fast they must respond.

> **Suggested defaults, tune per org.** These are sensible starting points, not industry standards. Set them against your incident history and business hours, then review quarterly.

| Tier | Severity | Channel | **MTTA target** | Escalation if not acknowledged | **MTTR target** | **Target share of alerts** |
|---|---|---|---|---|---|---|
| **Code RED (composite)** | Above P0 | Phone call, **everyone at once** | **5 min** | Re-call every 2 min until acknowledged | **1 h** | **<1%** |
| **Business** | P0 | Phone call | **5 min** | On-call, then EM at 10 min, then exec at 15 min | **1 h** | **~5%** |
| **Health check** | P1 | Phone call | **10 min** | On-call, then EM at 15 min, then senior EM at 30 min | **4 h** | **~15%** |
| **Traffic / performance** | P2 | Slack (page only if sustained) | **30 min** | EM at 60 min | **1 business day** | **~50%** |
| **Vendor** | P3 | Slack / email | **4 h** (business hours) | Owner, then EM next day | **Per vendor SLA** | **~15%** |
| **Cost** | P4 | Email / ticket | **1 business day** | Owner, then finance and EM weekly | **5 business days** | **~15%** |

## Definitions

- **MTTA (mean time to acknowledge):** first notification to a human acknowledging it. Measures the paging setup.
- **MTTR (mean time to restore):** first notification to customer impact ending. Measures recovery.
- **Target share:** percentage of all alerts in the tier. The health check for the whole estate.

## Design rules

- **Phone calls are for customer impact only.** Code RED, Business and Health check together should be about 20% of alerts.
- **Higher severity means shorter MTTA and faster escalation.** Every tier has a timer. A tier without one has no owner.
- **Only Code RED calls everyone at once.** All other tiers escalate step by step.
- **Severity lives in a label, not in the alert name.** Routing reads `priority: P0`, so changing severity never means renaming the alert.
