# 3 — The Error Budget

For **department managers** and **team leads**. Read [the basics](1-the-basics.md) first.

The error budget tells you, for every service, **where the team's work should go right now**:
new features, or reliability. It replaces opinion ("we feel the platform is unstable") with one
number everybody can read.

## What it is

```
error budget = 100% − SLO
```

The SLO is the reliability users need. Everything above it is room the team may spend: on
upgrades, experiments, new features, and on the failures that come with change.

| SLO | Error budget | In a 4-week window |
|---|---|---|
| 99% | 1% | 6 h 43 min of downtime, or 1 in 100 requests |
| 99.5% | 0.5% | 3 h 22 min, or 1 in 200 |
| 99.9% | 0.1% | 40 min, or 1 in 1,000 |

More targets: [availability math](../reference/availability-math.md).

## How it is counted

Every bad event or bad minute uses budget, **whoever caused it**: our own bugs and changes, a
dependency's outage, an interrupting maintenance. The SLO document lists what is excluded (for
example load tests, or problems the consumer caused).

There are two ways to count, depending on the SLI:

| SLI type | Budget is… | Example (SLO 99.5%, 4 weeks) |
|---|---|---|
| **Events** (requests, creates, upgrades) | a number of bad events | 12,000 VM creates → **60** may fail or be slow |
| **Time** (uptime) | a number of bad minutes | **3 h 22 min** of downtime |

**Rolling window:** the budget is always measured over the **last 4 weeks**. A bad day drops out
of the window 28 days later, so the budget recovers gradually. There is no reset date.

## The decision tree

The [error budget policy](../templates/error-budget-policy.md) turns the budget into a decision:
**what does the team do until the next check?** The team leader answers the questions below, in
order, in the weekly team meeting and before any risky change. The SLO dashboard shows the numbers.
The answers were agreed in advance in the policy, so nobody negotiates them during an incident.

```mermaid
flowchart TD
    Q1{"1 · Is the error budget used up?<br/>(SLO missed over the last 4 weeks)"}
    Q1 -->|No| Q2{"2 · Is more than 50%<br/>of it used?"}
    Q2 -->|No| G["🟢 Green<br/>Normal work"]
    Q2 -->|Yes| Y["🟡 Yellow<br/>Careful: reliability first"]
    Q1 -->|Yes| Q3{"3 · What used it?"}
    Q3 -->|"Our own service:<br/>a bug, a change, a mistake"| R1["🔴 Red<br/>Freeze · fix reliability"]
    Q3 -->|"A company-wide outage, another team's<br/>service that has frozen its changes,<br/>or traffic outside the SLO's scope"| R2["🔴 Red<br/>Freeze · feature work may continue"]
```

| Result | What the team does | What the manager does |
|---|---|---|
| 🟢 **Green** | Ships features, upgrades, experiments. Unused budget is wasted, so this is the time for planned risk such as migrations. | Nothing extra. Plan big changes for services that are green. |
| 🟡 **Yellow** | Risky changes (upgrades, migrations, changes to shared components) start only with the team leader's and on-call lead's OK. The reliability items behind the budget used so far move to the top of the backlog. Large changes that can wait, wait for green. | Expects less feature delivery from this team for a while, and protects its reliability work from new requests. |
| 🔴 **Red**, our own cause | Freezes all changes and releases except urgent fixes and security patches. Works on reliability until the service is back within its SLO. | Moves feature commitments out. Checks the post-incident review has a high-priority action. |
| 🔴 **Red**, outside cause | Freezes changes and releases the same way. The team may keep developing features, because fixing someone else's outage is not in its hands. | Follows up with the team or owner that caused it. |

Each service writes in its error budget policy **what the freeze covers**: one table of the change
types that are frozen (e.g. feature delivery, platform upgrades) and one of those that continue
(e.g. fixes, consumer self-service), each with a reason.

The result changes on its own as the window moves: a bad day leaves the 4-week window 28 days
later, and the budget it used comes back.

### Examples

A cluster service with an uptime SLO of 99.9%: **40 min** of error budget per 4 weeks. *Illustrative.*

| Situation | 1 · Used up? | 2 · Over 50%? | 3 · What used it? | Result and decision |
|---|---|---|---|---|
| A DNS blip took 8 min | No | No (20%) | — | 🟢 Next week's hub upgrade goes ahead as planned. |
| A bad config change took 18 min more (26 min) | No | Yes (65%) | — | 🟡 The hub upgrade needs the team leader's and on-call lead's OK; they move it to a quiet day with a rollback plan. Config validation goes to the top of the backlog. A large migration waits for green. |
| A node failure in our platform took 16 min more (42 min) | Yes (105%) | — | Our own service | 🔴 Freeze. The upgrade is postponed. The team works on faster node recovery until the service is back within its SLO. |
| Instead, a storage outage took the 16 min; the storage team has frozen its changes | Yes (105%) | — | Another team, frozen | 🔴 Freeze on our releases, but the team keeps developing the next feature. The manager follows up with the storage team. |
| 28 days after the DNS blip, its 8 min leave the window (34 min) | No | Yes (85%) | — | 🟡 Freeze lifted. Risky changes still need the OK. |


## How a manager uses it

**1. Decide where each team's work goes this month.**
Green: features. Yellow: a mix, with reliability first. Red: reliability only. Nobody has to argue
about it, because the policy was agreed in advance.

**2. Compare services across the department.**
The department view shows every service's budget on one page. A service that is red month after
month needs investment. A service that always ends with most of its budget unused can move faster,
or its SLO may be too loose.

**3. Plan the quarter.**
Look at **what used the budget**. Every incident's post-incident review records how much budget it
used, so incidents become comparable: *"this outage used 30% of our budget"*. The same kind of
problem using more than 20% over a quarter becomes a top-priority item in the next quarter's plan.

**4. Take risk on purpose.**
A planned migration or big upgrade is best done while the service is green. The budget is the
team's permission to take that risk.

**5. Talk to consumers and other teams with data.**
When a dependency used the budget, the dashboard shows it. The policy decides what happens: the
team may continue feature work if the other team has frozen its own changes.

## Common questions

**Is using the budget bad?** No. A budget that is never used means the team could move faster.
**Does another team's outage count?** Yes, users felt it. The policy decides whether the team must
react. **Can the budget be reset after a fix?** No. It recovers as the bad days leave the 4-week window.
**Who decides when people disagree about the budget?** The department manager.
