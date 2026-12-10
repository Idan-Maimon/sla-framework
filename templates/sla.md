# Service Level Agreement — `<Service name>`

> Published when ready, after Step 5. **One page**, in plain language for consumers. Write it only after the SLO has been met
> for about a quarter. Technical detail stays in the SLO document.

| | |
|---|---|
| **Version** / **Effective date** | |
| **Service owner** | |
| **Agreed with** | `<consumer representatives>` |
| **Next review** | `<≤ 12 months>` |
| **Based on** | `<link to SLO document>` |

## What the service is

`<One or two sentences in consumer terms.>`

## What we promise

Measured per **calendar month**.

| Commitment | SLA target | (Internal SLO, for reference) |
|---|---|---|
| `<e.g. Your VM is up>` | `<99% of the time>` | `<99.5%>` |
| `<e.g. A new VM is running>` | `<97% within 5 min>` | `<99% within 5 min>` |

Live status: `<dashboard link>` · Monthly report: `<where>`

## Shared responsibility

This SLA is a shared-responsibility agreement. Downtime inside the promise above is expected, and
each side plans for it.

| Who | Is responsible for |
|---|---|
| **We** (`<service team>`) | `<What the service is built to do for uptime, e.g. builds every cluster across three zones, with self-healing worker nodes and a self-service API, to meet the promise above>` |
| **You** (the consumer) | `<Designing your application for the uptime it needs. If it needs more than the promise above, run it active-active across sites.>` |

## Severity and support

The severity follows the promise: an incident that breaks it is Sev-1.

| Severity | When | Example | First response | Hours |
|---|---|---|---|---|
| **Sev-1** | The incident breaks a promise: it uses up the month's remaining allowance | `<…>` | `<15 min>` | `<24×7>` |
| **Sev-2** | Down or degraded, within the promise | `<…>` | `<1 h>` | `<24×7 / business hours>` |
| **Sev-3** | Minor issue or question | `<…>` | `<1 business day>` | Business hours |

On-call raises a Sev-2 to Sev-1 when the month's allowance runs out.
How to get help: `<ticket queue / channel>`

## Maintenance

`<When planned maintenance happens and how much notice is given (e.g. 5 business days, via channel X).>`

## Not covered

- Planned maintenance announced as above
- Problems caused by the consumer, including not meeting the responsibilities below
- `<preview features, guest OS issues, …>`

## What we need from you

- `<e.g. use supported images; run critical apps on ≥ 2 instances; stay within quota>`

## If we miss a promise

`<Department policy: written explanation and fix plan within 5 business days; escalation to the department manager if missed 2 months in a row.>`
