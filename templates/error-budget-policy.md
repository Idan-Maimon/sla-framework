# Error Budget Policy — `<Service name>`

> Based on [SRE Workbook Appendix B — Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/).
> **The text below is the department default.** Fill in the `<…>` blanks. Change a rule only if
> you have a reason, and write the reason down.

| | |
|---|---|
| **Authors** | |
| **Reviewers** | |
| **Approver** | `<department manager>` |
| **Approval date** / **Next review** | |
| **Applies to** | SLOs in `<link to SLO document>` |

## Service overview

`<One or two sentences. How often do changes and releases happen?>`

## Goals

- Protect users from repeated SLO misses.
- Give the team a fair, data-based way to balance reliability work with feature work.

## Non-goals

This policy is **not a punishment** for missing SLOs. Stopping change is undesirable. The policy
gives the team permission to focus on reliability when the data says it's needed.

## The decision tree

Measured on the error budget used over the **last 4 weeks**, per SLO. How to read it, with
examples: [the error budget](../guide/3-error-budget.md#the-decision-tree). The state of the service is
the worst state of its SLOs. Every SLO dashboard shows it.

| State | Budget used | What the team does |
|---|---|---|
| 🟢 **Green** | less than 50% | Releases and changes continue as normal. |
| 🟡 **Yellow** | 50% to 100% | See *Yellow* below. |
| 🔴 **Red** | 100%: SLO missed | See *Red* below. |

## Yellow: budget 50% to 100% used

- Risky changes (upgrades, migrations, changes to shared components) need the OK of the **team leader and the on-call lead** before they start.
- The reliability items behind the budget used so far move to the **top of the backlog**.
- Large changes that can wait are planned for when the service is green again.

## Red: error budget used up (SLO missed over the last 4 weeks)

- **Freeze** all changes and releases except urgent fixes and security patches, until the service is back within its SLO.
- The team **must** work on reliability if:
  - a bug or a procedural mistake in our own service used up the budget, or
  - a post-incident review shows a dependency we could make less critical.
- The team **may** continue feature work if:
  - the cause was a company-wide outage (e.g. data-center network), or
  - the cause was another team's service *and that team has frozen its own changes*, or
  - the budget was used by traffic outside the SLO's scope (load tests, security scans).

## What the freeze covers

`<For this service: the types of change that are frozen and those that continue, each with a reason.>`

**Frozen**

| Type | Includes | Reason |
|---|---|---|
| `<e.g. Feature delivery>` | `<e.g. controller and workflow code>` | `<…>` |

**Continues**

| Type | Includes | Reason |
|---|---|---|
| Fixes | Urgent fixes and security patches | Department default |
| `<e.g. Consumer self-service>` | `<…>` | `<…>` |

## Big incidents

- An incident that uses **more than 20% of the budget** in 4 weeks gets a post-incident review with at least one high-priority action item.
- The **same kind of problem** using more than 20% of the budget over a quarter becomes a top-priority item in the next quarter's plan.

## Escalation

If people disagree on the budget calculation or on the actions above, the **department manager**
decides.

## Background (for readers new to error budgets)

An error budget is `100% − SLO`. With a 99.9% SLO and 1,000,000 requests in 4 weeks, up to 1,000
can fail before the SLO is missed. While budget remains, the team can take risks. When it's gone,
the team reduces risk until it recovers. More, including the decision tree and how managers use
the budget: [the error budget](../guide/3-error-budget.md).
