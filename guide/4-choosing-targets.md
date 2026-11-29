# 4 — How We Choose the SLO and the SLA

Used in **Step 2** of [the framework](2-framework.md). Every target in an SLO document needs a
rationale, and this page shows where that rationale comes from.

## Three inputs

| Input | Question | Where it comes from |
|---|---|---|
| **1. The requirement** | What do users need from this operation (R1 Provision, R2 Modify…)? How much failure or delay can they live with? | User interviews, consumer teams, incidents and complaints |
| **2. The dependencies** | What do the services we can't work without promise us? | Their published SLOs and SLAs |
| **3. Measured data** | What do we deliver today? | 4 weeks of the SLI |

## The rule

The SLO sits **between what users need and what we can deliver**:

```
users need   ≤   SLO   ≤   the lower of: measured today, dependency ceiling
```

```
100% ─┬────────────────────────────────────────────
      │  dependency ceiling  99.75%   ← can't do better without extra engineering
      │  measured today      99.71%
      │  SLO                 99.5%    ← rounded down, inside the range
      │  SLA                 99%      ← looser than the SLO
      │  users need          99%      ← the requirement
```

## Step by step

**1. Start from the requirement.** For each SLI, write down what the users of that requirement
need, in their words: *"a VM that is down more than a few hours a month stops our work"* → users
need about **99%** uptime.

**2. List the dependencies** the requirement can't work without, with their targets:

| Dependency | Needed for | Owner | Its SLO | Its SLA |
|---|---|---|---|---|
| OpenShift cluster | All | Platform team | 99.9% | 99.8% |
| Storage | R1, uptime | Storage team | 99.9% | 99.8% |
| DC network | All | Network team | 99.95% | 99.9% |

A dependency without an SLO is a risk. Record it, and ask its owner for one.

**3. Calculate the dependency ceiling.** Dependencies in series multiply:

```
ceiling = 99.9% × 99.9% × 99.95% ≈ 99.75%
```

This is the best the service can be before any failure of its own. Details and redundancy:
[availability math](../reference/availability-math.md).

**4. Compare with what you measured** and **round down**: measured 99.71%, ceiling 99.75% → SLO **99.5%**.

**5. Check the SLO against the need.** The SLO (99.5%) is above the need (99%), so users are covered.
If the need were **above** the ceiling, the service can't meet it as built. Choose one, and write it down:

| Option | Example |
|---|---|
| **Engineer for it** | Redundancy across zones or sites that share nothing |
| **Ask the dependency for more** | A tighter SLO from the storage team |
| **The consumer designs for it** | The application runs active-active across two sites (see below) |
| **Aspirational SLO** | Track the higher target with no policy attached until it can be met |

**6. Set the SLA from the SLO.** The SLA is **looser than the SLO**, by about half a "nine" (SLO
99.5% → SLA 99%), so the team reacts on the error budget before the promise is at risk. Compare the
SLA with your dependencies' **SLAs**: you can promise consumers only what your dependencies
promise you. In the example the dependency SLAs multiply to 99.8% × 99.8% × 99.9% ≈ 99.5%, so an SLA
of **99%** is safe.

**7. Write the rationale** in the SLO document: the need, the ceiling, the measurement, and which
option you chose if the need was above the ceiling.

## When an application needs more than the platform provides

A single cluster, site or service has a ceiling. An application that needs close to 100% gets
there by running **active-active across two sites** that share nothing:

```
two independent sites at 99.5% each:  1 − (0.005 × 0.005) ≈ 99.997%
```

That is the **shared responsibility** in every SLA: the platform builds every cluster across three
zones, with self-healing worker nodes and a self-service API, to meet its SLA, and the application team designs the application for the uptime it needs. See
[the basics](1-the-basics.md#sla--a-shared-responsibility).

## Checklist for reviewers

- [ ] Every SLO names the **requirement** and the **user need** behind it.
- [ ] Every critical **dependency** is listed with its SLO and SLA, or marked as having none.
- [ ] The SLO is at or below the **dependency ceiling** and the **measured** value.
- [ ] The SLA is **looser** than the SLO and within what the dependencies' **SLAs** allow.
- [ ] If the need is above the ceiling, the chosen **option** is written down.
