# Runbook: <alert name>

| | |
|---|---|
| **Tier / severity** | <business / P0> |
| **Owner** | <team> |
| **MTTA / MTTR target** | <5 min / 1 h> |
| **Dashboard** | <link> |

## What it means

<One or two sentences on the customer or business impact.>

## First 5 minutes

1. Acknowledge the page.
2. Open the dashboard and confirm the impact is real (not a scrape or deploy blip).
3. Check recent changes: deploys, config, feature flags, infrastructure maintenance.
4. If more than one team is affected, join the incident channel; a Code RED may already be open.

## Likely causes and fixes

| Cause | How to confirm | Fix |
|---|---|---|
| <cause> | <query, log or check> | <action, rollback, failover> |

## Escalate when

- Not mitigated within <N> minutes, or
- Impact spreads to another service.

## After the incident

- Record timeline, MTTA and MTTR.
- Was the alert actionable? If not, raise it in the monthly [fatigue review](../docs/06-alert-fatigue-metrics.md).
