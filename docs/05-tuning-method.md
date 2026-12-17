# 5. Tuning method

How to take an alert from idea to paging without guessing.

## 1. Shadow first

Ship the new alert with a `shadow` label that routes **only to a Slack channel**. Nobody is paged. Run it for at least a week of normal traffic, ideally through one real incident.

## 2. Backtest against history

Run the expression over the last 30 to 90 days at a 1-minute step and count:

- **How often it would have fired**, and at what hours (night pages cost more).
- **Whether it caught the real incidents**, and how many minutes after they started.
- **How many firings were noise** (fired, nobody would have acted).

Compare windows and holds side by side. From [case study 01](../case-studies/01-composite-p0-master-alert/README.md):

| Window | Hold | Real outages caught | Pages in 90 days |
|---|---|---|---|
| 2m | 2m | 2 of 2 | higher (misses overlaps that flap) |
| **3m** | **2m** | **2 of 2, 2 min after start** | **lowest** |
| 5m | 2m | 2 of 2 | more repeat pages |
| 10m | 2m | 2 of 2 | most repeat pages |

Pick the setting with the fewest pages that still catches every real incident.

## 3. Choose window and hold deliberately

- **Window** (`max_over_time(...[3m])`) is memory: how long a signal still counts after it was last seen. Longer windows join flapping signals, but keep the alert open longer.
- **Hold** (`for` / pending period) is the confirmation check: the condition must stay true this long before anyone is called. Longer holds remove blips, but delay every real page.
- **Delay to phone = hold + routing wait.** With a 2-minute hold and 0s group wait, phones ring about 2 minutes after the condition becomes true.

## 4. Test the whole path, not just the rule

Fire a test alert through the real route and confirm, person by person, that phones ring. The rule is rarely the problem. Personal notification settings, missing contact methods and stale rosters are.

## 5. Go live, keep measuring

Remove the shadow label, keep the backtest numbers in the rule's comments, and include the alert in the monthly [fatigue review](06-alert-fatigue-metrics.md).
