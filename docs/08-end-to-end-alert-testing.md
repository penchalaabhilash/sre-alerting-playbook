# 08. End-to-end alert testing

A rule that evaluates correctly is not the same as a phone that rings with the right words. Test the whole chain: **rule, routing, call text, roster's phones, and auto-closure**.

## Three kinds of evidence

| Evidence | Proves | Cost |
|---|---|---|
| **Backtest** (run the expression over past data, 1-minute step) | The logic fires when it should and stays silent when it should not | None: read-only |
| **Render test** (run the call template locally with sample labels) | The spoken sentence for each case | None |
| **End-to-end test** (test alerts through the real route) | Routing, call text, phones, auto-closure | Calls the real roster: announce it first |

Use all three before paging leadership with a new alert.

## Pattern: a time-boxed test alert

To test anything that depends on an alert **clearing** (a resolution call, auto-resolve, a follow-up alert), the test alert must stop on its own. Resolving the incident in the paging tool does not stop the rule.

```yaml
- alert: code-red-master-test
  for: 0s
  labels:
    code_red: "true"              # same route as the real alert
    service: code-red-master-test # own incident
  expr: |
    (
      label_replace(label_replace(vector(1), "p0_team", "team-payments", "", ""),
                    "p0_alert", "payments-health-check-down", "", "")
      or
      label_replace(label_replace(vector(1), "p0_team", "team-web", "", ""),
                    "p0_alert", "web-errors", "", "")
    )
    and on() (vector(time()) > 0)   # START (unix time); 0/0 = never fires
    and on() (vector(time()) < 0)   # END
```

- Ship it with **START = END = 0**, so applying it calls nobody.
- When ready, set START to a few minutes after the call text is deployed and END about 10 minutes later.
- Pair it with a copy of the dependent alert that watches the **test** alert's name (for example `code-red-resolved-test` reading `ALERTS{alertname="code-red-master-test"}`). The real alerts are never touched.
- Give `-test` alerts a "Test call." prefix in the call template.
- Remove both test alerts in the same change that switches on the real one.

## Deploy order

Alert rules and call templates often ship through **different pipelines** with different delays (for example: rules applied instantly by Terraform, templates deployed a few minutes later by CI after merge).

- **Ship call-text changes first.** If a test alert fires before the new template is live, the first call reads the old text, and an open incident will not call again with the new one.
- **Do not merge the main branch between plan and apply.** Many plan/apply tools reject an apply whose plan came from an older commit.
- **Expect the tool to lock the folder** for an open change. Close stale changes on the same folder before opening the test.

## Checklist

- [ ] Backtest and render test pass
- [ ] Roster told the time and that calls start with "Test call."
- [ ] Call-text change deployed before the test window
- [ ] Each call: acknowledge, do **not** resolve by hand (auto-closure is part of the test)
- [ ] Evidence captured: paging tool timeline ("acknowledged by phone"), alert graph, chat notifications
- [ ] Test alerts removed in the go-live change
