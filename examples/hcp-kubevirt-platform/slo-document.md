# SLO Document — Hosted OpenShift Clusters on KubeVirt (HCP + KubeVirt)

> Built with this framework. **New service.** No production data exists yet, so every
> target is a **starter value marked "ad hoc"**. They are replaced with measured values after the
> first 4 weeks of data (Step 2). Internal names are deliberately left out.

| | |
|---|---|
| **Status** | Draft |
| **Version** | 0.1 |
| **Authors** | Platform architect · `<platform service owner>` |
| **Reviewers** | `<peer architect>` · `<on-call lead>` |
| **Approver** | `<department manager>` |
| **Approval date** | — |
| **Revisit date** | 4 weeks after measurement goes live, then monthly for the first quarter |

## Service overview

The platform gives tenants **OpenShift clusters on demand**. Each tenant cluster is a HyperShift
**hosted cluster (HC)**: its control plane runs as pods on a shared management hub (Customer MCE),
and its workers are **KubeVirt VMs** drawn from a pre-built warm pool. Every tenant cluster spans
**three availability zones**, with one NodePool per zone, each on a separate KubeVirt (KV) cluster.
Tenants have read-only access and change their clusters through GitOps or the self-service catalog.

**Users:** tenant teams that run their workloads on hosted clusters.
*(The platform team and the OCP enablement team operate and support the service. They are not the users whose happiness these SLOs measure.)*

**Requirements:**

| ID | Requirement | What the user does |
|---|---|---|
| R1 | Provision | Request a new cluster and receive a working cluster |
| R2 | Modify | Add workers to a NodePool and get them Ready |
| R3 | Upgrade | Move control plane and workers to a new version without breaking workloads |
| R4 | Decommission | Delete the cluster and free its resources |

Between requirements, tenants also need the cluster to **stay available**: the cluster API answers
(deploy, GitOps sync, `oc get`) and worker nodes keep running. This is the **Running clusters**
group in the SLI tables.

```mermaid
flowchart LR
    T[Tenant] -->|GitOps / catalog| GIT[Git + ArgoCD]
    T -->|API| HCP[Hosted control plane<br/>3× API · 3× etcd<br/>on Customer MCE]
    GIT --> TMP[Temporal workflows]
    TMP --> MCE[Customer MCE<br/>stretched over 3 zones]
    MCE --- HCP
    HCP --> NP1[NodePool zone A<br/>VMs on KV cluster A]
    HCP --> NP2[NodePool zone B<br/>VMs on KV cluster B]
    HCP --> NP3[NodePool zone C<br/>VMs on KV cluster C]
    NP1 & NP2 & NP3 --> INFRA[Storage · DC network · DNS]
    SEED[Seed cluster per zone<br/>hosts KV control planes] -.-> NP1 & NP2 & NP3
    INV[Inventory Controller<br/>+ warm pool] -.->|not in request path| MCE
```

**Critical dependencies:**

| Dependency | Needed for | Owner | Has an SLO? |
|---|---|---|---|
| Customer MCE (hub) | API availability (hosts the control planes), R1/R2/R3 | Platform team | Not yet (internal) |
| KV clusters (one per zone) | Worker availability, R2 | Platform team | Not yet (internal) |
| Seed cluster (one per zone) | KV control planes. Running VMs continue if it fails, but no scaling or upgrade in that zone. | Platform team | Not yet (internal) |
| Shared storage | Worker availability (live migration), etcd | Storage team | **Needed** |
| DC network | All | Network team | **Needed** |
| DNS | API availability (API endpoints), R1 (Redfish) | Network/DNS team | **Needed** |
| Identity provider | API login (soft: existing tokens keep working) | IAM team | **Needed** |
| Git + ArgoCD, Temporal | R1/R2/R3 (changes only, not runtime) | Platform team | Not yet (internal) |
| Warm pool / Inventory Controller | R1/R2 latency. By design it is never in the request path. | Platform team | Not yet (internal) |
| OCP release registry | R3 | External (Red Hat) | Public |

## SLIs and SLOs

Window: **4-week rolling** for Running clusters. **Rolling quarter** for Cluster provisioning,
NodePool modification and Control-plane upgrade, because these are low-volume events and a 4-week
ratio would swing on a single failure. All targets are starter values (ad hoc).

### Running clusters

| Category | SLI | SLO |
|---|---|---|
| Availability | **API.** The proportion of tenant API requests to the hosted cluster API that succeed. Measured from `apiserver_request_total` on each HCP's kube-apiserver (scraped on the Customer MCE): non-5xx ÷ all, excluding 429 throttling caused by the tenant. **Plus** a blackbox probe of `/readyz` on every HC API endpoint every 30 s, from outside the hub, so that DNS and network failures are counted too. *Why: every tenant action (deploy, GitOps sync, `oc get`) goes through the API, so a failed API call is the most direct pain a tenant feels.* | 99.9% |
| Availability | **Workers.** The proportion of worker-node-minutes in which a node that should be Ready is Ready. Measured from `kube_node_status_condition{condition="Ready",status="true"}` per HC, summed over node-minutes ÷ expected node-minutes. **Excluded:** a node drained by a NodePool roll the tenant scheduled (`maxUnavailable: 1`), only while the tenant's upgrade window is open; a node still not Ready when the window closes counts from then on. Nodes being removed by a scale-down are also excluded. *Why: tenant workloads run on the workers, so a node that is not Ready takes away capacity the tenant is counting on.* | 99.5% |

### Cluster provisioning

| Category | SLI | SLO |
|---|---|---|
| Availability | The proportion of valid provision requests that end with the HC Available and all three NodePools at the requested size. Measured from the catalog/Temporal create workflow outcome and the `HostedCluster` condition `Available=True` plus all NodePools `ReadyReplicas == Replicas`. Excluded: quota or capacity rejection given to the tenant up front, and invalid specs. *Why: a failed provision leaves the tenant with no cluster at all.* | 99% |
| Latency | The proportion of valid provision requests where the HC is Available with all three NodePools at the requested size within the threshold. Measured from the request time in the create workflow to the same done condition as above. Same exclusions. *Why: tenants plan their projects around how long a new cluster takes.* | 90% within 60 min · 99% within 120 min |

### NodePool modification

| Category | SLI | SLO |
|---|---|---|
| Availability | The proportion of nodes requested in scale-ups that become Ready. Measured from the `update-nodepool` workflow: new target − old size = nodes requested; NodePool `ReadyReplicas` reaching the target = nodes delivered. Excluded: requests rejected up front by the pre-flight capacity check. *Why: a node that never arrives is capacity the tenant asked for and does not have.* | 99% |
| Latency | The proportion of scale-up requests where the new nodes are Ready within the threshold. Measured from `update-nodepool` workflow start to NodePool `ReadyReplicas` reaching the new target. Each request counts once. Same exclusions. *Why: tenants scale up when they need capacity now, e.g. for a load peak.* | 95% within 30 min |

### Control-plane upgrade

| Category | SLI | SLO |
|---|---|---|
| Latency | The proportion of control-plane upgrade runs that complete without manual intervention within 1 hour. Measured from the upgrade workflow outcome and the `HostedCluster` version conditions. A run counts as bad if it needed a human step, ended in the DLQ, or took longer than 1 hour. *Why: the platform runs control-plane upgrades for every tenant, so an upgrade that stalls or needs a person does not scale to the fleet.* | 95% within 1 h |

**Left out, for now:**

| Group | Category | SLI | Why |
|---|---|---|---|
| Decommission | Availability | Deletes completed and resources freed | Low user pain. |
| Running clusters | Latency | API response time | E.g. 99% of non-watch requests < 1 s. Add once API availability is stable. |
| Running clusters | Availability | Live-migration transparency | No reliable measurement yet. |

## Error budget

| SLI | SLO | Window | Budget |
|---|---|---|---|
| API availability | 99.9% | 4 weeks | 0.1% of requests (≈ 40 min of full outage) |
| Worker availability | 99.5% | 4 weeks | 0.5% of node-minutes (≈ 3 h 22 min per node) |
| Provisioning availability | 99% | Quarter | 1% of provisions |
| Provisioning latency | 90% within 60 min | Quarter | 10% of provisions |
| Provisioning latency | 99% within 120 min | Quarter | 1% of provisions |
| Modification availability | 99% of requested nodes | Quarter | 1% of requested nodes |
| Modification latency | 95% within 30 min | Quarter | 5% of scale-ups |
| Control-plane upgrade latency | 95% within 1 h | Quarter | 5% of control-plane upgrade runs |

Response to budget exhaustion: [error budget policy](error-budget-policy.md).

## Clarifications and caveats

- **Excluded from all SLIs:** load tests, requests the tenant caused (invalid manifests, quota), and workloads
  inside tenant clusters (the tenant's own apps).
- **Planned worker reboots** inside a tenant-chosen upgrade window are excluded from worker
  availability. The exclusion ends when the window closes: a node that is still not Ready counts
  from then on. Rolls forced by the version-skew deadline (workers may trail the control plane by
  at most two minors) are **not** excluded, because the platform decides their timing.
- **Seed cluster failure** stops scale and upgrade in one zone but not running workers. It shows up
  in NodePool modification, not worker availability. That is intended.
- **Known measurement gaps:**
  - Provisioning and modification need the request timestamp and the requested size recorded by
    the provision/scale workflow.
  - Worker availability needs worker-node metrics from every hosted cluster in central monitoring.
- **Idea for later reviews:** per-tenant SLO tracking (the workbook's "bucketing" idea, i.e. how many tenants are inside SLO).

## Change log

| Version | Date | Change | Approved by |
|---|---|---|---|
| 0.1 | 2026-11-08 | First draft from the framework | — |
