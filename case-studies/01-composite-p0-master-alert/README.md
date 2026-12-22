# Case study 01: Code RED composite P0 master alert

**Context:** a multi-team food-ordering platform (ordering, payments, menu, kiosk, POS integrations, delivery-partner integrations). Each team pages its own on-call for its own P0s. Names, IDs and numbers here are anonymised.

## Symptom

During two real outages, several teams were paged for their own P0s at the same time. Each team worked its own alert. Nobody saw that the whole platform was down, and leadership heard about it late. One of the two outages carried a large revenue impact.

Single-service P0 paging was working as designed. It was missing a layer above it.

## Requirement

From the Head of Engineering, in one line:

> When there are two or more P0s raised anywhere in the system, Code RED should be triggered.

## Design

| Decision | Choice | Why |
|---|---|---|
| What counts as a P0 | Any alert labelled `pd_priority: P1` (pages a team) **or** `priority: P0` | Some paging rules were missing the `priority` label. Using only one label would have missed alerts that fired in both real outages |
| What counts as "two" | Two **distinct** alerts (`alertname` + team), any team, including the same team | Matches the requirement. One rule firing for several pods or gateways counts once |
| Window | `max_over_time(ALERTS{...}[3m])` | A P0 seen firing in the last 3 minutes still counts, so flapping P0s in one incident still overlap |
| Hold | `for: 2m` | Removes blips. Phones ring about 2 minutes after the second P0 |
| Who is called | Whole roster at once: SRE core, all EMs, Head of Engineering, CTO | A platform-wide outage needs cross-team coordination immediately |
| Repeat | Every 2 min x3 until acknowledged; re-page after 1 h if resolved while still firing | An open incident is deduplicated, so no call storms |

The rule is in [rule.yaml](rule.yaml), routing in [routing.yaml](routing.yaml), the spoken call in [call-template.tmpl](call-template.tmpl).

## Evidence: backtest

90 days of history, 1-minute step, 2-minute hold:

| Result | Value |
|---|---|
| Real multi-team outages caught | **2 of 2**, each **2 minutes** after the start, one page each |
| Total Code RED events | 17 (23 pages); most from one team raising 2 P0s together |
| Night pages | 4 |

The 3-minute window gave the fewest pages of the windows tested (2m, 3m, 4m, 5m, 10m) with the same catch rate. See [tuning method](../../docs/05-tuning-method.md).

## Rollout

1. **Shadow:** the master carried `code_red_master: shadow` and routed to Slack only. Ran for several days.
2. **Paging tests:** three rounds with temporary always-firing test P0s through the real route. Round 1 showed only one person's phone rang. The escalation policy was right; the other members' personal notification rules were email-only. Fixed and re-tested until the whole roster confirmed the call.
3. **Call message:** tuned with the Head of Engineering to state impact and next action.
4. **Live demo** to the Head of Engineering with two simulated P0s, then the test alerts were removed.
5. **Go-live:** shadow label and route removed, roster widened to all EMs, Head of Engineering and CTO.

## What the call says

Generic, built from the team and the alert name, so no per-alert setup is needed:

> "Code Red. P0 alerts are firing on multiple services: payments down, orders slow. Possible major outage. Acknowledge now and join the P0 incident channel on Slack."

Each team is named once, with the most serious state: down > traffic drop > slow > errors. At most 3 teams are read, then "and N more".

## Lesson after go-live

On the first night, a planned managed-database maintenance dropped connections for several services. Two "DB connection lost" P0s fired together, twice, and Code RED called the roster both times. The alert behaved correctly; the maintenance runbook had no silence step. Fix: [silence the composite alert during planned maintenance](../../docs/07-maintenance-windows.md), keep the team P0s active. Since phase 2, silence `code-red-resolved` too, or each maintenance blip also brings a resolution call.

## Phase 2: resolution call

**Ask (CTO):** "We need to know when an incident closed." Leadership got a call when Code RED started, but nothing when it ended.

| Decision | Choice | Why |
|---|---|---|
| Mechanism | A second alert, `code-red-resolved`, that **fires** when the master clears | The paging tool closes incidents silently on resolve. Per-person "notify on resolve" rules would apply to every page, not just Code RED |
| Logic | P0s seen in the master in the last 3 minutes, `unless` the master is still firing | Fires about 1 minute after Code RED clears, carries the P0s that recovered |
| Lifetime | About 2 minutes, then it clears and its incident auto-resolves | Nobody has to close it |
| Counting | No `priority` / `pd_priority` label | The master never counts it as a P0 |
| Call | Same sentence builder as the master | "Code Red resolved. These P0 alerts have cleared: payments down, orders slow. No action needed." |

Rule: [rule.yaml](rule.yaml) (`code-red-resolved`). Call: [call-template.tmpl](call-template.tmpl).

**Evidence**

- **Backtest** on every real Code RED to date (9 clears, including a planned-maintenance night with 3 Code REDs): fired within 1 minute of each clear, never while Code RED was still firing.
- **End-to-end test** with a [time-boxed test alert](../../docs/08-end-to-end-alert-testing.md): test Code RED fired and called the roster, cleared on its own 10 minutes later, the resolution call followed about 1 minute after and was answered by phone, and both incidents auto-resolved.

**What went wrong first**

1. The first test used an always-firing alert. It proved the call text but not auto-closure, because the alert never cleared. The fix was a test alert with a start and end time.
2. The first test call read the tool's default text. The alert went live instantly, the call template a few minutes later through a separate pipeline. Since then: **call text ships first**.
3. A rule-change apply failed because the main branch had been merged in after the plan. Re-plan, then apply, with no merges in between.

**Known limitation:** the call names the P0s seen in Code RED's last 3 minutes. A P0 that recovered earlier in a long Code RED is not named.

## Takeaways

- A composite alert adds a **coordination tier** without touching any team's own alerts.
- **Count distinct alerts, not series**, or one noisy rule becomes a Code RED by itself.
- **Backtest before paging leadership.** The numbers made the go-live decision easy.
- **Test phones, not just rules.** The rule worked first time; people's notification settings did not.
- **Close the loop with a call, not just an incident state.** A resolution alert tells leadership the outage is over without anyone watching a dashboard.
- **Test what clears, not only what fires.** Auto-closure needs a test alert that stops on its own.
