# Error Budget Policy — Hosted OpenShift Clusters on KubeVirt

> Starts from the [department default](../../templates/error-budget-policy.md). This page lists
> only the **service-specific additions and changes**, each with its reason. Everything else in
> the default applies unchanged.

| | |
|---|---|
| **Authors** | Platform architect · `<platform service owner>` |
| **Reviewers** | `<peer architect>` · `<on-call lead>` |
| **Approver** | `<department manager>` |
| **Approval date** / **Revisit date** | — / with the SLO document |
| **Applies to** | SLOs in the [SLO document](slo-document.md) |

## Service overview

Hosted OpenShift clusters for tenants. Control planes run on a shared hub, and workers are KubeVirt
VMs across three zones. The platform team changes the platform often: hub, KV and seed cluster
upgrades, workflow and controller releases, and inventory changes. Tenants change their own
clusters through GitOps.

## What the freeze covers

The default policy freezes "changes and releases". For this platform:

**Frozen**

| Type | Includes | Reason |
|---|---|---|
| Feature delivery | Workflow and controller code, catalog changes | Most of the platform's risk comes from its own changes |
| Platform upgrades | Hub (MCE), KV cluster and seed cluster upgrades | Same |
| Configuration changes | Warm-pool and inventory settings, unless the change is the fix | Same |
| Tenant onboarding | Onboarding waves. Single tenants continue. | Waves add load and risk at once |

**Continues**

| Type | Includes | Reason |
|---|---|---|
| Fixes | Urgent fixes and security patches | Department default |
| Tenant self-service | Creating, scaling and upgrading their own clusters through the catalog | Goes through the same automation the SLOs measure. The freeze protects tenants and keeps them working. |
| Mandatory upgrades | Worker rolls forced by the version-skew deadline, treated like security patches | Missing the deadline would push clusters out of support |
| Capacity | New KV cluster, more servers | Adds capacity and keeps the platform's behaviour the same |

## Who caused it: the dependency rule

The platform team owns most of the stack: hub, KV clusters, seed clusters, workflows and the
Inventory Controller. Budget burned by **any of these is the team's own** and the default "must work
on reliability" rule applies.

The "another team caused it" exception applies only to **storage, DC network, DNS and the identity
provider**, and only when that team has frozen its own changes (default rule). The platform team
then still:
- adds the incident to that team's dependency review, and
- checks whether the dependency can be made less critical (default rule).

## Big incidents (addition)

In addition to the default 20% rule:
- **Zone loss.** Any event that takes down a whole zone (KV cluster, seed cluster or storage) gets
  a post-incident review, even if the budget impact was small. Surviving zone loss is the core design promise.
- **Empty warm pool.** If a pool is empty when a tenant request arrives, the incident is reviewed
  even if no SLO was missed. It is the early warning for provisioning and modification latency.

## Escalation

Platform service owner → department manager (default).
