# 7. Maintenance windows

Planned maintenance (database failover, cache upgrade, cluster upgrade) is the most predictable source of false pages, and the easiest to prevent.

## What happens without a silence

A managed database failover drops connections for a few minutes. Every service using that database fires its "connection lost" P0 at once. The composite alert sees two or more P0s and does exactly what it was built for: it calls the whole roster, CTO included, for an event everyone already knew about.

The alert was right. The process was missing a step.

## Runbook step

Before planned maintenance on shared infrastructure:

1. **Silence the composite alert and its resolution alert** for the window plus a 15-minute buffer. Matcher: `alertname =~ <composite-alert-name>|<resolution-alert-name>` (or `code_red = "true"`).
2. **Do not silence the team P0s.** Their own on-call still sees them, so a problem that outlasts the maintenance is not hidden.
3. **Announce the window** in the incident channel with start, end and the silence link.
4. **Remove the silence early** if the maintenance finishes early.

Alternatives: a maintenance window on the paging service, or a time-based mute in the alerting tool. Prefer the narrowest option that covers the event.
