# SLO Document — `<Service name>`

> Based on [SRE Workbook Appendix A — Example SLO Document](https://sre.google/workbook/slo-document/).
> Keep it short. Replace everything in `<…>`. Store in git next to the service code.
> How to fill it in: [the framework](../guide/2-framework.md).

| | |
|---|---|
| **Status** | Draft / Approved |
| **Version** | 1.0 |
| **Authors** | `<architect>` · `<service owner>` |
| **Reviewers** | `<peer architect>` · `<on-call lead>` |
| **Approver** | `<department manager>` |
| **Approval date** | |
| **Revisit date** | `<monthly for the first quarter, then quarterly>` |

## Service overview

*Filled in at Step 1 (authors).*

`<2–4 sentences: what the service does, for whom, and its main parts.>`

**Users:** `<who>`

**Requirements:**

| ID | Requirement | What the user does |
|---|---|---|
| R1 | Provision | `<e.g. request a VM and receive it running>` |
| R2 | Modify | |
| R3 | Upgrade | |
| R4 | Decommission | |

**Diagram:** `<link or a small mermaid diagram: components, request flow, critical dependencies>`

**Critical dependencies:**

| Dependency | Needed for | Owner | Has an SLO? |
|---|---|---|---|
| `<service>` | `<R1, provisioning latency…>` | `<team>` | `<yes: 99.9% / not yet>` |

## SLIs and SLOs

*Groups, categories and SLIs filled in at Step 1; how each SLI is measured and the SLO at Step 2 (authors).*

All SLOs use a **4-week rolling window** unless stated otherwise (rare requirements may use a quarter).

One table per **group**: a requirement (e.g. provisioning), or the service **while it runs**.
**Category** is **Availability** (did it work? is it up?) or **Latency** (how long did it take? is
it fast?). The **SLI** says what is measured, how, and why it matters to users. Keep **five or
fewer** SLIs in total.

### `<Running service>`

| Category | SLI | SLO |
|---|---|---|
| Availability | `<The proportion of minutes the service is up and reachable. Measured from … Excluded: … Why: …>` | `<99.5%>` |
| Latency | `<The proportion of requests answered within the threshold. Measured from … Why: …>` | `<99% within X>` |

### `<Provisioning>`

| Category | SLI | SLO |
|---|---|---|
| Availability | `<The proportion of valid provision requests that reach Ready. Measured from <query ÷ query>. Excluded: … Why: …>` | `<99%>` |
| Latency | `<The proportion of valid provision requests Ready within the threshold. Measured from … Why: …>` | `<90% within X · 99% within Y>` |

### `<Upgrade>`

| Category | SLI | SLO |
|---|---|---|
| Availability | `<The proportion of upgrades completed with no manual step. Measured from … Why: …>` | |

**Left out, for now:**

| Group | Category | SLI | Why |
|---|---|---|---|
| `<Decommission>` | `<Availability>` | `<Deletes completed and resources freed>` | `<e.g. low user pain; revisit at next review>` |

## Rationale

*Filled in at Step 2 (authors).*

`<Per SLI, where the numbers come from: "rounded down from measured 4-week performance (dates)",
or "ad hoc — no data yet, revisit after 4 weeks". Mention the dependency check and any user feedback.
Be honest: if a target was chosen rather than measured, or has not yet been checked against user
experience, say so.>`

## Error budget

*Filled in at Step 2 (authors).*

| SLI | SLO | Budget (window) |
|---|---|---|
| `<Provisioning availability>` | `<99%>` | `<1% of provisions ≈ N>` |
| `<Running service availability>` | `<99.5%>` | `<0.5% ≈ 3 h 22 min in 4 weeks>` |

How we respond when the budget is used up: see the [error budget policy](error-budget-policy.md).

## Clarifications and caveats

*Filled in at Step 2 (authors).*

- `<What is excluded from the SLIs, e.g. quota rejections, load tests, consumer-initiated stops>`
- `<Known gaps in measurement and the plan to fix them>`
- `<Aspirational SLOs, if any. Tracked, but no policy actions attached>`

## Change log

*Updated at every Step 5 review (authors + approver).*

| Version | Date | Change | Approved by |
|---|---|---|---|
| 1.0 | | First version | `<department manager>` |
