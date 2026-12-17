# 3. Escalation paths

Two escalation styles cover every tier.

## Staged escalation (P0 to P4)

The first responder gets the alert. If nobody acknowledges within the tier's timer, the next level is added.

```
T+0      On-call engineer (+ EM for P0)
T+10m    Engineering manager            (P0)
T+15m    Senior EM / Head of            (P0), exec for business-critical flows
```

Use it when one team can fix the problem and leaders only need to know if the first line is stuck.

## Simultaneous escalation (Code RED)

Everyone on the roster is called at the same time: SRE core, all EMs, Head of Engineering, CTO.

```
T+0      Whole roster, phone call
T+2m     Re-call everyone not yet acknowledged (repeat x3)
```

Use it only when the problem is bigger than one team. Waiting 15 minutes to wake the people who coordinate across teams is exactly the delay Code RED removes.

## Implementation notes (PagerDuty-style tools)

- **Simultaneous:** one escalation level whose target is a schedule with an **every-member** layer, so the whole roster is on call together.
- **Staged:** one escalation level per step, each with its own delay.
- **Repeat:** the policy repeats 2 to 3 times so an unanswered call is retried.
- **Personal notification rules decide whether a phone rings.** The policy can be correct while a person's rules only send an email. Make "high urgency: phone, immediately" part of roster onboarding, and test it.

## Roster hygiene

- Every member has a phone contact method and a high-urgency phone rule.
- Leave is handled with overrides, not by removing people.
- Review the roster when people join, leave or change role.
