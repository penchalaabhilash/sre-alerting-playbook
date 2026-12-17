# 1. Alert taxonomy

Every alert belongs to exactly one tier. The tier decides severity, channel, who is called and how fast. If an alert does not fit a tier, it is not ready to ship.

| Tier | Nature of alert | Typical signals | Who it protects |
|---|---|---|---|
| **Code RED (composite)** | Two or more P0s at the same time: a platform-wide outage | Derived from other alerts, never a raw metric | The whole business |
| **Business** | A revenue or customer flow is failing | Order failure rate, payment confirmation failures, checkout unreachable | Customers and revenue |
| **Health check** | A service or its dependency is down | No ready pods, DB or cache connection lost, synthetic check failing | Service availability |
| **Traffic / performance** | A service is degraded but still serving | p95/p99 latency, 5xx ratio, throughput drop vs baseline | User experience |
| **Vendor** | A third-party provider is degraded | Payment gateway, delivery partner or POS provider errors | Integrations |
| **Cost** | Spend is outside the expected range | Budget burn, unexpected resource growth | Budget |

## Rules

- **One alert, one tier.** If an alert seems to belong in two tiers, split it into two alerts.
- **Business beats technical.** "Orders are failing" is a stronger page than "CPU is high". Page on symptoms; keep causes on dashboards and in Slack.
- **Composite alerts are their own tier.** They are built from other alerts (see [case study 01](../case-studies/01-composite-p0-master-alert/README.md)), so they inherit the filtering the underlying alerts already do.

## Shape of a healthy alert estate

The pyramid is about **impact**, not volume. Few, sharp alerts at the top; more, quieter alerts at the bottom.

```
            Code RED          <1%   phone, everyone at once
          Business            ~5%   phone
        Health check         ~15%   phone
      Traffic / performance  ~50%   Slack, page only if sustained
    Vendor                   ~15%   Slack / email
  Cost                       ~15%   email / ticket
```

An audit that finds most phone pages coming from the traffic tier is the most common sign that tuning is overdue.
