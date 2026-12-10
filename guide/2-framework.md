# 2 - Framework

Based on the Google SRE Workbook chapter [Implementing SLOs](https://sre.google/workbook/implementing-slos/).
Read [the basics](1-the-basics.md) first if SLI / SLO / error budget are new to you.

## 1. Overview

**One document drives the framework.** The authors create the
[SLO document](../templates/slo-document.md) and fill it in, the department manager approves it,
on-call watches the service against it, and regular reviews keep it right. The SLA comes last.

```mermaid
flowchart LR
    S1["1 · Create<br/>the SLO document"] --> S2["2 · Build and measure<br/>for SLO targets"]
    S2 --> S3["3 · Send<br/>for approval"]
    S3 --> S4["4 · Watch<br/>dashboard + alerts"]
    S4 --> S5["5 · Review<br/>and improve"]
    S5 --> S4
    S5 -. when ready .-> SLA["Publish the SLA"]
```

## 2. Principles

| # | Principle | In practice |
|---|---|---|
| P1 | **Users first** | Every SLI measures what users of a requirement (R1 Provision, R2 Modify…) experience. |
| P2 | **Few SLIs** | Five or fewer per service: the ones where users hurt most when they fail. |
| P3 | **Start from data, improve later** | Your first SLO doesn't have to be right. Measure, round down, agree, and improve it at every review. |
| P4 | **The error budget decides** | What the team works on follows the [decision tree](3-error-budget.md#the-decision-tree), agreed in advance in the error budget policy. |
| P5 | **SLA last, looser than the SLO** | The SLA is published after about a quarter of meeting the SLOs, and sits about half a "nine" below them. |
| P6 | **Shared responsibility** | The service keeps its SLA; consumers design for the uptime they need. Breaking the SLA is Sev-1, downtime within it is Sev-2. |

## 3. Roles

| Role | Who | Responsible for |
|---|---|---|
| **Authors** | **Architect** + **service owner** (the team leader) | The SLO document and error budget policy: every section, including which rows go in the SLI table |
| **Reviewers** | **Peer architect** + **on-call lead** | Confirming the SLIs, the targets and the error budget policy before approval |
| **Approver** | **Department manager** | Approving the documents; settling disagreements |
| **On-call** | Whoever runs the service and is on call | The dashboard and alerts |
| **Consumers** | Representatives of the main consuming teams | Agreeing the SLA |

## 4. Artifacts

| Artifact | What it holds | Written by | Approved by | When | Stored |
|---|---|---|---|---|---|
| **[SLO document](../templates/slo-document.md)** | Users, requirements, dependencies, ≤ 5 SLIs, targets, rationale, error budgets, caveats | Authors | Department manager, after the reviewers confirm | Steps 1–3; a new version at every review | In git next to the service code, linked from the service catalog |
| **[Error budget policy](../templates/error-budget-policy.md)** | What the team does when the service is green, yellow or red | Authors (department default, blanks filled in) | Department manager | Steps 2–3 | With the SLO document |
| **[SLA](../templates/sla.md)** | The promise to consumers: targets, shared responsibility, severities, support | Authors, agreed with consumers | Department manager | When ready, after about a quarter of meeting the SLOs | Published in the service catalog |
| **SLO dashboard and alerts** | Each SLI against its target, budget left, green / yellow / red | On-call | — | Step 4 | Monitoring stack |

## 5. Lifecycle

| Step | Input | Activities | Output | Owner | Done when |
|---|---|---|---|---|---|
| **1. Create the SLO document** | The service, its users | Users, requirements, diagram, choose ≤ 5 SLIs | Service overview, SLI tables (one per group), each SLI written out | Authors | Overview complete; ≤ 5 SLIs, each saying what is measured and why; left-out candidates listed with a reason |
| **2. Build and measure for SLO targets** | SLI table | Build the measurement, measure 4 weeks, round down, check requirement and dependencies | Targets, error budgets, rationale, caveats, error budget policy | Authors | Every row has a working query, a target, a window, a budget and a rationale |
| **3. Send for approval** | Filled-in SLO document and policy | Reviewers confirm; approver approves | Approved documents, revisit date | Department manager | Both documents approved, with names and dates |
| **4. Watch** | Approved SLOs | Dashboard, budget alerts, weekly check | Live dashboard and alerts | On-call | Dashboard and alerts live; on-call knows what they mean |
| **5. Review and improve** | Revisit date, incidents, user feedback | Compare with reality, decide, update | New document version | Authors + department manager | Review recorded in the change log |
| **When ready: publish the SLA** | About a quarter of met SLOs | Fill in the SLA, agree with consumers | Published SLA, monthly report | Authors + department manager | SLA published; monthly report automated |

Steps 4 and 5 are a loop: watch, review, update the document, watch again.

## 6. Cadence

| When | What | Who |
|---|---|---|
| **Weekly** | 2 minutes on the dashboard in the team meeting: green, yellow or red, and what used the budget | Team, led by the team leader |
| **Every incident** | The post-incident review records how much budget the incident used. More than 20% gets a high-priority action item. | On-call + authors |
| **Monthly, then quarterly** | SLO review on the revisit date: monthly for the first quarter, then quarterly | Authors + department manager |
| **Monthly** | SLA report, once the SLA is published | Generated from the dashboard metrics |
| **Quarterly** | Planning: the same kind of problem using more than 20% of the budget becomes a top-priority item | Department manager + team leaders |
| **Yearly** | SLA review with consumers | Authors + consumers |

## 7. Governance

- **Approval:** one approver, the department manager, after the reviewers confirm.
- **Disagreements:** the authors adjust and resend. If it can't be settled, the department manager decides.
- **Changes:** every change is a new version with a line in the change log. Changed targets go through the reviewers and the department manager again.
- **Error budget:** the [decision tree](3-error-budget.md#the-decision-tree) in the error budget policy decides what the team works on.
- **Severity:** an incident that breaks the SLA is Sev-1; downtime within the SLA is Sev-2.
- **Missed SLA:** a written explanation and fix plan within 5 business days; escalation to the department manager if missed two months in a row.

---

## Step details

### Step 1 — Create the SLO document

**Fills in:** the service overview, and the SLIs (category, SLI, specification) · **Owner:** authors

1. Copy the [SLO document template](../templates/slo-document.md) into the service's repository.
2. Pick **one service**. If your product has several parts, start with the most important one and add the others later.
3. Write down **who the users are**: people, teams or systems whose happiness you're optimising.
4. List the **requirements**: the business operations the service provides, each with an ID.
   Typically **R1 Provision**, **R2 Modify**, **R3 Upgrade** and **R4 Decommission**. Ask users
   which ones matter most to them.
5. Draw a **simple diagram**: main components, how requests flow, and the critical dependencies.
6. Decide **what to measure**. The SLIs are grouped: one **group** per requirement (e.g. VM
   provisioning, VM modification), plus one group for the service **while it runs**. Each SLI in a
   group has one of two **categories**:

   | Category | For a requirement | While the service runs |
   |---|---|---|
   | **Availability** | Did it work? | Is it up? |
   | **Latency** | How long did it take? | Is it fast? |

   For a VM service:

   | Group | Category | Good ÷ total |
   |---|---|---|
   | VM provisioning | Availability | VM creates that reached Running ÷ valid creates |
   | VM provisioning | Latency | VM creates Running within 5 min ÷ valid creates |
   | VM modification | Availability | changes applied ÷ valid changes |
   | VM modification | Latency | changes applied within 2 min ÷ valid changes |
   | Platform upgrade | Availability | upgrades with no manual step ÷ all upgrades |
   | Platform upgrade | Latency | upgrades done within 1.5 h ÷ all upgrades |
   | VM decommission | Availability | deletes completed and freed ÷ all deletes |
   | Running VMs | Availability | minutes VMs are reachable ÷ minutes they should run |
   | Running VMs | Latency | disk I/O faster than 10 ms ÷ all I/O |

7. **Choose five or fewer SLIs** where users hurt most when they fail, and that happen often enough
   to measure. List the others under *Left out, for now*, with a reason.
   > VM service: *VM provisioning availability and latency · Running VMs availability*. Decommission rarely hurts anyone → later.
8. Write each **SLI** in plain words: what is measured, and **why** it matters to users: *"The
   proportion of VM create requests that reach Running within the threshold. Why: teams wait for
   the VM before they can start work."* The **SLO** column holds the target. For latency SLIs,
   consider **two thresholds**, one for typical requests and one for the slow tail
   (e.g. *90% within 2 min · 99% within 5 min*).

**Tip:** ask 2–3 users *"tell me about the last time this service let you down"*. Their answers
show which requirements matter and how much delay or failure they will tolerate.

**Covered elsewhere:** security, cost, how easy the service is to change, and similar qualities
are checked by pipeline checks and architecture reviews. See the
[cloud architecture principles](https://github.com/Idan-Maimon/cloud-architecture-principles).

### Step 2 — Build and measure for SLO targets

**Fills in:** how each SLI is measured and its SLO target · Rationale · Error budget · Clarifications and caveats ·
the [error budget policy](../templates/error-budget-policy.md) · **Owner:** authors

1. **Build the measurement** for each SLI and add **how it is measured** to the SLI: *"Measured
   from metric X in Prometheus ÷ metric Y, excluding quota rejections"*.
   - **Use data you already have.** If logs exist today but probes would take weeks to build, use
     the logs. You can improve the measurement later.
   - **Rare requirements** (upgrade, decommission) produce few events, so one failure swings the
     percentage. Use a longer window (a quarter).
2. **Measure 4 weeks** of each SLI. For a new service, run it (or a probe against it) for 4 weeks
   first. If you must set a target before you have data, write *"ad hoc — no data yet"* in the rationale.
3. **Round down** to a sensible number: that's your **starter SLO**.
   Workbook example: measured 97.123% → SLO **97%**; measured p90 latency 432 ms → **90% of requests < 450 ms**.
4. Use a **4-week rolling window**: it always contains the same number of weekends.
5. Calculate the **error budget**: `100% − SLO`, as allowed failures or minutes in the window.
6. **Check against the requirement and your dependencies.** The SLO sits between what users need
   and what your dependencies allow. See [choosing the SLO and SLA](4-choosing-targets.md).
7. Look back at the 4 weeks: **did the bad days match real incidents?** If not, adjust the SLI.
8. **Write the rationale, honestly.** If a target was chosen rather than measured, say so; it tells
   future readers where better evidence is needed.
9. Write the **clarifications and caveats**: what the measurement misses and what is excluded.
   Planned maintenance in a window the consumer chose (e.g. node reboots during their upgrade
   window) is excluded until the window closes. Maintenance whose timing the service decides counts.
10. Fill in the **error budget policy**. The template holds the department defaults; only the blanks
    need filling. Add **what the freeze covers** for your service: one table of the change types
    that are frozen and one of those that continue, each with a reason.

**Current performance is a starting point.** If users need better than today, record it as an
**aspirational SLO** (Step 5) rather than setting a target you'll miss every day.

### Step 3 — Send for approval

**Owner:** department manager

1. The authors send the SLO document and the error budget policy to the reviewers and the department manager.
2. The **reviewers** confirm, in one short meeting with the authors:

   | Reviewer | Confirms that… |
   |---|---|
   | **Peer architect** | The SLIs measure what users of each requirement experience, and the targets fit the requirement and the dependencies. |
   | **On-call lead** | The targets can be met without heroics, constant firefighting or burnout. |

3. The **department manager** approves both documents and sets the revisit date. By authoring the
   policy, the **team leader** commits the team to pause risky work and fix reliability when the budget is gone.
4. Store both documents **in git, next to the service code**, and link them from the service catalog.

**When the reviewers disagree,** a target needs to change: the SLO is too strict (on-call objects),
technically unsound (the peer architect objects), or too loose (the authors think users would suffer first). The
authors adjust and resend.

### Step 4 — Watch: dashboard and alerts

**Owner:** on-call

1. Build an **SLO dashboard** per service: each SLI against its target, error budget left, green /
   yellow / red, and the trend over 4 weeks.
2. Set up **error budget alerts**: **page** when the budget is used fast (e.g. 2% of it in 1 hour),
   **ticket** when it is used slowly but steadily (e.g. 10% in 3 days).
   Details: [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/). Tools such as Pyrra or
   Sloth generate these rules (see [open questions](../ideas/open-questions.md)).
3. In the **weekly team meeting**, spend 2 minutes on the dashboard and follow the
   [decision tree](3-error-budget.md#the-decision-tree).
4. In **post-incident reviews**, record how much budget each incident used: *"this outage used 30% of our budget."*

### Step 5 — Review and improve

**Owner:** authors + department manager · **When:** on the revisit date: monthly for the first quarter, then quarterly

1. **Compare the SLO with reality.** Count incidents, tickets and user complaints. Did the bad
   periods show up as budget drops? Did budget drops match real user pain?
2. **Decide** (simplified from the workbook's decision matrix; full version in [reference](../reference/decision-matrix.md)):

   | SLO | Users | Do this |
   |---|---|---|
   | Met | Happy | Fine. Consider moving faster or spending effort elsewhere. |
   | Met | Unhappy | SLO too loose or measuring the wrong thing → **tighten** it or **fix the SLI** |
   | Missed | Happy | SLO too strict → **loosen** it |
   | Missed | Unhappy | Real problem → follow the **error budget policy**, fix reliability |
   | Missed, nothing happens | Don't notice | Not worth measuring → move the row to **Left out, for now**, with the reason |
   | Missed, nothing happens | Unhappy | SLO without teeth → fill in the **error budget policy** (Step 2) and **send for approval** (Step 3) |

   If running the service takes a lot of manual work (toil), fix that as well.
3. **Improve the measurement** if it misses real problems: measure closer to the user (load
   balancer or probe instead of server logs), or add a missing row.
4. **Aspirational SLO:** if users need more than you can deliver today, track the better target
   alongside the real one, with no policy actions attached, until you can meet it.
5. Update the SLO document: new version, new revisit date, a line in the change log.

### When ready — publish the SLA

**Owner:** authors, approved by the department manager · **When:** after about a quarter (3 monthly reviews) of met, stable SLOs

1. Fill in the one-page **[SLA template](../templates/sla.md)**.
2. Set each SLA target **looser than the SLO**: about half a "nine" (SLO 99.5% → SLA 99%). For
   latency, write the percentage and the threshold together in the target: *97% within 5 min*.
3. Add the **shared responsibility** (what the service owns, and what the consumer designs for,
   e.g. active-active across sites), **severities** (breaking the SLA is Sev-1, downtime within it
   is Sev-2), support hours and response times, planned maintenance, exclusions, and what happens
   on a breach. See [the basics](1-the-basics.md#sla--a-shared-responsibility).
4. Agree it with representatives of the main consumers. The department manager approves it, and
   it is published in the service catalog.

> The workbook notes that an SLA is a *business* agreement: it applies when users are so unhappy
> you owe them something. Internally that means an explanation, a fix plan and escalation.
