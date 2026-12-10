# SLO Document — VM-as-a-Service

> ILLUSTRATIVE EXAMPLE. Numbers and metric names are not real.

| | |
|---|---|
| **Status** | Approved |
| **Version** | 1.1 |
| **Authors** | Platform architect · Virtualization team tech lead (service owner) |
| **Reviewers** | Peer architect · On-call lead |
| **Approver** | Department manager |
| **Approval date** | 2027-02-01 |
| **Revisit date** | 2027-03-01 (monthly during the first quarter) |

## Service overview

VM-as-a-Service lets application teams create and run Linux and Windows virtual machines on the
shared OpenShift platform (OpenShift Virtualization / KubeVirt). Requests come through GitOps,
the API or the portal.

**Users:** application teams running production and test workloads in VMs.

**Requirements:**

| ID | Requirement | What the user does |
|---|---|---|
| R1 | Provision | Create a VM and log into it |
| R2 | Modify | Resize or restart a VM |
| R3 | Upgrade | VMs keep running while the platform is upgraded |
| R4 | Decommission | Delete a VM and free its resources |

```mermaid
flowchart LR
    U[Application team] -->|GitOps / API / portal| API[OpenShift API<br/>+ KubeVirt]
    API --> VM[Running VMs]
    API --> REG[Image registry]
    VM --> STO[Storage]
    VM --> NET[DC network]
```

**Critical dependencies:**

| Dependency | Needed for | Owner | Has an SLO? |
|---|---|---|---|
| OpenShift cluster | All | Platform team | 99.9% |
| Storage | Running VMs availability, R1 | Storage team | 99.9% |
| DC network | All | Network team | 99.95% |
| Image registry | R1 only | Platform team | Not yet |

## SLIs and SLOs

4-week rolling window.

### Running VMs

| Category | SLI | SLO |
|---|---|---|
| Availability | The proportion of VM-minutes in which a VM that should be running is reachable. Measured as `sum(sum_over_time(probe_success{job="vm-probe"}[4w]))` ÷ `sum(count_over_time(probe_success{job="vm-probe"}[4w]))`: one probe per VM (guest agent / TCP 22) every minute. VMs stopped by the consumer are excluded. *Why: teams run their workloads in the VMs, so an unreachable VM is a workload outage.* | 99.5% |

### VM provisioning

| Category | SLI | SLO |
|---|---|---|
| Availability | The proportion of valid VM create requests that reach *Running*. Measured as VMIs reaching Running ÷ all valid create requests (provisioning API counter). Quota denials and invalid specs excluded. *Why: a failed create leaves the team without the VM it needs.* | 99.5% |
| Latency | The proportion of valid VM create requests that reach *Running* within the threshold. Measured as VMIs reaching Running within N s (`kubevirt_vmi_phase_transition_time_from_creation_seconds_bucket{phase="Running"}`) ÷ all valid create requests (provisioning API counter). *Why: teams wait for the VM before they can start work.* | 90% within 2.5 min · 99% within 5 min |

**Left out, for now:**

| Group | Category | SLI | Why |
|---|---|---|---|
| VM modification | Availability, Latency | Resizes and restarts applied, and how fast | Less frequent and causes little user pain. Revisit at the Q2 review. |
| Platform upgrade | Availability | Upgrades completed with no manual step | Platform upgrades use live migration; interruptions already show up in Running VMs availability. |
| VM decommission | Availability | Deletes completed and resources freed | Rarely hurts anyone. |
| Running VMs | Latency | Disk I/O response time | No reliable per-VM I/O metric yet. |

## Rationale

Measured over 4 weeks before go-live (synthetic probe plus pilot users), then rounded:

| SLI | Measured | Starter SLO |
|---|---|---|
| Provisioning availability: creates that reached Running | 99.71% (12,444 of 12,480) | 99.5% |
| Provisioning latency: created within 5 min | 99.29% (12,391 of 12,480) | 99% within 5 min |
| Provisioning latency: p90 create time | 2 min 10 s | 90% within 2.5 min |
| Running VMs availability | 99.71% | 99.5% |

**Dependency check:** OpenShift × storage × network = 0.999 × 0.999 × 0.9995 ≈ 99.75% at best,
so a 99.9% uptime SLO is not realistic without multi-cluster placement. That option is recorded as a
possible future aspirational SLO.

**Review note:** at approval, the on-call lead asked for 5 min rather than 3 min for the provisioning
latency tail threshold, because large Windows images make first boots slow.

## Error budget

| SLI | SLO | Budget (4 weeks) |
|---|---|---|
| Provisioning availability | 99.5% | 0.5% of creates (≈ 62 at current volume) |
| Provisioning latency | 99% within 5 min | 1% of creates (≈ 125) |
| Provisioning latency | 90% within 2.5 min | 10% of creates (≈ 1,250) |
| Running VMs availability | 99.5% | 0.5% of VM-minutes (equivalent to 3 h 22 min of downtime for every VM) |

Response to budget exhaustion: [department default error budget policy](../../templates/error-budget-policy.md), no changes.

## Clarifications and caveats

- Excluded: quota denials, invalid VM specs, VMs stopped by their owner, load tests.
- Known gap: the KubeVirt metric only counts VMs that *eventually* start. The denominator in both
  provisioning SLIs uses the provisioning API's request counter so that creates which never start still count as bad.
- Live-migration interruptions are not measured separately yet. To be considered at the Q2 review.

## Change log

| Version | Date | Change | Approved by |
|---|---|---|---|
| 1.0 | 2027-01-04 | First version | Department manager |
| 1.1 | 2027-02-01 | Monthly review: image-registry outage used 40% of the provisioning latency budget → image cache added. SLOs unchanged. | Department manager |
