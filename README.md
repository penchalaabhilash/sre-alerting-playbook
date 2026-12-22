# SRE Alerting Playbook

A framework for how an organisation **defines, tunes, routes and escalates** alerts, with real case studies.

Most alerting problems are not tooling problems. They come from alerts with no tier, no owner, no response target and no tuning method, so every alert ends up as a phone call. This playbook gives each alert a place, a channel, a response time and a test before it is allowed to wake anyone up.

## The framework in one table

| Tier | Severity | Channel | MTTA | MTTR | Target share |
|---|---|---|---|---|---|
| **Code RED (composite)** | Above P0 | Phone, everyone at once | 5 min | 1 h | <1% |
| **Business** | P0 | Phone | 5 min | 1 h | ~5% |
| **Health check** | P1 | Phone | 10 min | 4 h | ~15% |
| **Traffic / performance** | P2 | Slack, page if sustained | 30 min | 1 business day | ~50% |
| **Vendor** | P3 | Slack / email | 4 h | Vendor SLA | ~15% |
| **Cost** | P4 | Email / ticket | 1 business day | 5 business days | ~15% |

*Suggested defaults, tune per org.* Full table with escalation paths: [docs/02](docs/02-severity-channels-and-targets.md).

## Contents

**Framework**
1. [Alert taxonomy](docs/01-alert-taxonomy.md): six tiers and what belongs in each
2. [Severity, channels and response targets](docs/02-severity-channels-and-targets.md): MTTA, MTTR, escalation, target share
3. [Escalation paths](docs/03-escalation-paths.md): staged vs simultaneous, roster hygiene
4. [Alert quality rules](docs/04-alert-quality-rules.md): what an alert needs before it can page
5. [Tuning method](docs/05-tuning-method.md): shadow, backtest, window and hold, path testing
6. [Alert fatigue metrics](docs/06-alert-fatigue-metrics.md): what to measure month over month
7. [Maintenance windows](docs/07-maintenance-windows.md): stop planned work from paging leadership
8. [End-to-end alert testing](docs/08-end-to-end-alert-testing.md): backtest, render test, time-boxed test alerts, deploy order

**Case studies**
- [01: Code RED composite P0 master alert](case-studies/01-composite-p0-master-alert/README.md): two or more P0s anywhere call the whole leadership roster at once. Backtested on 90 days, caught both real outages 2 minutes after start. Phase 2 adds an automatic resolution call when it clears, tested end to end.

**Templates**
- [Alert definition](templates/alert-definition-template.yaml)
- [Alert review checklist](templates/alert-review-checklist.md)
- [Runbook](templates/runbook-template.md)

## Principles

- **Page on impact, not on causes.**
- **Every alert has an owner, a tier, a runbook and a response target.**
- **Shadow and backtest before paging anyone.**
- **Test the phones, not just the rule.**
- **Measure fatigue monthly and delete what nobody acts on.**

## Related

- Production incident cases (symptom, evidence, root cause, fix): private casebook, available on request.

Examples are anonymised. Names, IDs and numbers do not refer to any real system.
