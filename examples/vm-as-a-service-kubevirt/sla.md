# Service Level Agreement — VM-as-a-Service

> ILLUSTRATIVE EXAMPLE.

| | |
|---|---|
| **Version** / **Effective date** | 1.0 / 2027-04-01 |
| **Service owner** | Virtualization team manager |
| **Agreed with** | Representatives of the three largest consuming teams |
| **Next review** | 2028-04-01 |
| **Based on** | [SLO document v1.1](slo-document.md) |

## What the service is

Self-service Linux and Windows virtual machines on the shared OpenShift platform.

## What we promise

Measured per calendar month.

| Commitment | Promise | (Internal SLO) |
|---|---|---|
| Your VM is up and reachable | 99% of the time | 99.5% |
| A new VM is running within 5 minutes | 97% of requests | 99% |

Live status: *VM-as-a-Service SLO dashboard* · Monthly report: service catalog page

## Shared responsibility

This SLA is a shared-responsibility agreement. Up to 7 h 12 min of VM downtime a month is inside
the promise, and each side plans for it.

| Who | Is responsible for |
|---|---|
| **We** (virtualization team) | Running VMs across three zones, with self-service creation and live migration during maintenance, and keeping them reachable at least 99% of the time |
| **You** (the consumer) | Running critical applications on at least 2 VMs. An application that needs more than 99% runs active-active across two sites. |

## Severity and support

| Severity | When | Example | First response | Hours |
|---|---|---|---|---|
| **Sev-1** | A promise is broken: the month's allowance is used up | VMs have been unreachable for 7 h 12 min this month and are still down | 15 min | 24×7 |
| **Sev-2** | Down or degraded, within the promise | Many VMs unreachable for 30 min; creates very slow; a single team's production VMs down | 1 h | 24×7 |
| **Sev-3** | Minor issue or question | One test VM misbehaving; how-to questions | 1 business day | Business hours |

On-call raises a Sev-2 to Sev-1 when the month's allowance runs out.
How to get help: ticket queue *VMaaS*, or the on-call page for Sev-1 and Sev-2.

## Maintenance

Platform maintenance live-migrates VMs without interruption and may happen at any time. Anything
that may interrupt VMs is announced 5 business days ahead in the platform-announcements channel.

## Not covered

- Announced maintenance as above
- Problems inside the guest OS or the consumer's application
- VMs that cannot be live-migrated because of consumer choices (e.g. node pinning, local disks)
- Preview features (e.g. GPU passthrough)

## What we need from you

- Use supported OS images with the guest agent installed.
- Run critical applications on at least 2 VMs.
- Stay within your namespace quota.

## If we miss a promise

A written explanation and fix plan within 5 business days. If we miss two months in a row, the
service owner presents a reliability plan to the department manager.
