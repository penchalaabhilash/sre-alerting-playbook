# Alert review checklist

Copy into the pull request that adds or changes an alert.

- [ ] **Owner:** `team` label set to the team that will be woken up
- [ ] **Tier and severity:** `tier` and `priority` labels set, matching [the framework](../docs/02-severity-channels-and-targets.md)
- [ ] **Actionable:** the responder can do something within the tier's MTTA
- [ ] **Symptom, not cause:** pages on user or business impact; causes stay on dashboards
- [ ] **Aggregated:** one incident produces one alert, not one per pod or gateway
- [ ] **Hold set:** `for` / pending period is at least 1 to 2 minutes
- [ ] **Plain-language summary:** a sleepy human understands the impact in one line
- [ ] **Runbook and dashboard links** present and working
- [ ] **Backtest:** run over 30 to 90 days; numbers recorded in the annotation
- [ ] **Shadow period:** routed to Slack only before it pages
- [ ] **Path tested:** a test firing reached the intended people through the real route
- [ ] **Maintenance:** if it can fire during planned maintenance, the runbook says how to silence it
