# SLO & SLA Framework

> **Status:** DRAFT v0.2 · **Owner:** Architecture · **Based on:** [Google SRE Workbook — Implementing SLOs](https://sre.google/workbook/implementing-slos/)

A simple, repeatable way for any team to say **how reliable its service should be**, **measure it**,
and **act on it**. It works for new services and for services already running.

🎤 **[View the stakeholder presentation](https://idan-maimon.github.io/sla-framework/presentation/)** — opens in the browser

## The whole framework on one page

```mermaid
flowchart LR
    S1["1 · Create<br/>the SLO document"] --> S2["2 · Build and measure<br/>for SLO targets"]
    S2 --> S3["3 · Send<br/>for approval"]
    S3 --> S4["4 · Watch<br/>dashboard + alerts"]
    S4 --> S5["5 · Review<br/>and improve"]
    S5 --> S4
    S5 -. when ready .-> SLA["Publish the SLA"]
```

**The process is filling in one document**, the SLO document. The authors (architect + team leader)
fill it in, a peer architect and the on-call lead review it, and the department manager approves it.

| Step | Question it answers | Output |
|---|---|---|
| **1. Create the SLO document** | Who uses the service, and what do we measure? | Service overview, requirements (R1…), ≤ 5 SLIs grouped by requirement |
| **2. Build and measure for SLO targets** | What target is good enough? | Working measurement, SLO targets over a 4-week rolling window, error budgets, rationale, **error budget policy** |
| **3. Send for approval** | Are the targets sound, and can the people who run the service meet them? | Approved **SLO document** + **error budget policy** |
| **4. Watch** | Are we on track right now? | Dashboard + error budget alerts |
| **5. Review and improve** | Are the targets still right? | New document version: monthly at first, quarterly later |
| **When ready: publish the SLA** | What do we promise consumers? | Short **SLA**, looser than the SLO, once the SLO has proven stable |

👉 The full framework: **[guide/2-framework.md](guide/2-framework.md)**

## Where do I start?

| Your service is… | Start at |
|---|---|
| **New** — not yet in production | Step 1, during design. Start measuring before go-live. |
| **Running, but has no SLOs** — monitoring and alerts only, "100% uptime" assumed | Step 1, using your existing metrics history |
| **Running, has an SLO/SLA nobody acts on** | Step 2 — fill in the error budget policy and check your SLIs, then send for approval (Step 3) |

## You're done when…

These four conditions come straight from the SRE Workbook:

- [ ] The SLOs are approved by everyone involved as **right for the users**.
- [ ] The people who run the service agree the SLOs **can be met under normal conditions**.
- [ ] Everyone has committed to **using the error budget to make decisions** — written down in an error budget policy.
- [ ] There is a **process for reviewing and improving** the SLOs.

## What's in this repo

| Folder | For | Read time |
|---|---|---|
| [`guide/1-the-basics.md`](guide/1-the-basics.md) | Everyone — SLI, SLO, error budget, SLA in plain words | 5 min |
| [`guide/2-framework.md`](guide/2-framework.md) | Team leads — the framework: principles, roles, artifacts, lifecycle, cadence, governance, and the details of each step | 15 min |
| [`guide/3-error-budget.md`](guide/3-error-budget.md) | Department managers and team leads — how the error budget works and how to use it to decide where work goes | 10 min |
| [`guide/4-choosing-targets.md`](guide/4-choosing-targets.md) | Authors and reviewers — how the SLO and SLA are set from the requirement, the dependencies and measured data | 10 min |
| [`templates/`](templates/) | Copy these: SLO document, error budget policy, SLA | — |
| [`examples/vm-as-a-service-kubevirt/`](examples/vm-as-a-service-kubevirt/) | A short filled-in example (illustrative numbers) | 10 min |
| [`examples/hcp-kubevirt-platform/`](examples/hcp-kubevirt-platform/) | A real service in progress: hosted OpenShift clusters on KubeVirt, targets set before production data | 15 min |
| [`for-managers.md`](for-managers.md) | Department manager — what this is, what to decide | 3 min |
| [`presentation/`](presentation/) | Stakeholder slides — **[open live](https://idan-maimon.github.io/sla-framework/presentation/)**, or open `index.html` locally (works offline) | 9 slides |
| [`reference/`](reference/) | Optional depth: availability math, decision matrix, links | — |
| [`ideas/`](ideas/) | Open questions and future ideas | — |
