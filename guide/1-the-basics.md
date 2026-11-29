# 1 — The Basics (5-minute read)

Four words, explained with one running example: a service that gives teams **virtual machines**.

## SLI — what we measure

A **Service Level Indicator** is a number that tells us how well the service is doing *from the
user's point of view*. We always write it the same way:

```
SLI = good events ÷ total events
```

> *"Of all VM create requests, how many produced a running VM within 5 minutes?"*
> 9,950 good out of 10,000 total → **SLI = 99.5%**

Because it's always a percentage between 0% (nothing works) and 100% (nothing is broken), every
SLI looks the same, and the same dashboards and alerts work for all of them.

## SLO — the target

A **Service Level Objective** is the target for an SLI over a time window.

> *"99% of VM create requests produce a running VM within 5 minutes, over a rolling 4 weeks."*

The SLO is the line between *"users are happy"* and *"users start complaining"*.
**100% is the wrong target**: it costs a fortune, users can't tell the difference, and you could
never change anything again, because change is the biggest cause of outages.

## Error budget — the failure we're allowed

```
error budget = 100% − SLO
```

> SLO 99% → the budget is 1%. With 10,000 creates in 4 weeks, **100 may fail or be slow**.
> One bad upgrade that broke 30 creates used **30% of the budget**.

The error budget turns reliability into a simple rule everyone can follow, a decision tree with three results:

| Budget used (last 4 weeks) | What we do |
|---|---|
| 🟢 Less than 50% | Ship features, upgrade, experiment. Unused budget is wasted. |
| 🟡 50% to 100% | Risky changes need an extra OK; reliability work moves up. |
| 🔴 Used up | Pause risky changes and fix reliability until the budget recovers. |

The budget decides, not opinions. That rule is written in the **error budget policy**. For managers,
the budget shows where each team's work should go: [the error budget](3-error-budget.md).

## SLA — a shared responsibility

A **Service Level Agreement** is what we *promise* consumers, plus what happens if we break the promise.

> *"VM provisioning: 97% within 5 minutes per month. Sev-1 support response: 15 minutes, 24×7."*

- The SLA is always **looser than the SLO**, so we notice and react before breaking the promise.
- It comes **last**: first prove the SLO works, then promise something.
- How the targets are chosen, from requirements and dependencies: [choosing the SLO and SLA](4-choosing-targets.md).

**The SLA is a shared-responsibility agreement.** It states how much downtime the service may have
in a month. Each side owns its part:

| Who | Is responsible for |
|---|---|
| **The platform** (e.g. the OpenShift cluster team) | Building every cluster across three zones, with self-healing worker nodes and a self-service API, to meet the SLA |
| **The application team** | Designing the application for the uptime it needs. An application that needs close to 100% runs **active-active across sites**, so it keeps running when one cluster or site is down |

**The SLA sets the severity.** Downtime inside the SLA is expected and planned for:

| Severity | When | Example (cluster uptime SLA 99.5% = 3 h 36 min a month) |
|---|---|---|
| **Sev-1** | The incident **breaks the SLA**: it uses up the month's remaining SLA allowance | The cluster has been down 3 h 36 min this month, and is still down |
| **Sev-2** | The service is down or degraded, **within the SLA** | A cluster is down for 40 min; active-active applications keep running on the other site |
| **Sev-3** | Minor issue or question | One node slow to restart; a how-to question |

On-call watches the remaining SLA allowance during a Sev-2 and raises it to **Sev-1** when the
allowance runs out, not after the month ends.

## How they fit together

```
 SLI  ── measured against ──▶  SLO  ── looser version promised as ──▶  SLA
(what)                       (target)                                (promise)
                                │
                                └── 100% − SLO = error budget ──▶ error budget policy (what we do)
```

## Who is involved

The workbook names three parties who must agree: the product owner, the developers and the
operators. In our organisation:

| Who | Role in the framework | Their question |
|---|---|---|
| **Architect** | Designs the service; author of the SLO document | "Do the SLIs and targets reflect what users need?" |
| **Team leader** (service owner) | Author; commits the engineers to act on the error budget | "Will we really pause features when the budget runs out?" |
| **Engineers** | Build and change the service | "Can we build the measurement?" |
| **On-call lead** | Reviewer, for the people who run the service | "Can we meet this without heroics?" |
| **Peer architect** | Reviewer, for technical soundness | "Do the SLIs and targets hold up?" |
| **Department manager** | Approver; settles disagreements | "Is this right for our users and our department?" |
