# Resource footprint

How big a cluster a default `scobasic` installation of Stakater Cloud Orchestrator (SCO) needs, and how much of it SCO itself uses.

## Cluster size

For a three-node cluster that runs OpenShift, ODF storage and SCO together, we recommend:

| | Per node | Whole cluster |
|---|---|---|
| **Recommended** | 32 vCPU, 128 GB memory | 96 vCPU, 384 GB memory |

Each node also needs a 120 GB OS disk and a 1 TB data disk for ODF. ODF keeps three copies of every volume, so each node's data disk holds all the SCO volumes (see [Storage](#storage)). If your storage is provided elsewhere, start from 3 × 24 vCPU / 96 GB.

This recommendation comes from larger SCO platforms that run more than `scobasic`, so it is on the generous side. We have not yet measured a cluster that runs only `scobasic`; until then there is no tested minimum.

Virtual machines and other workloads you run through SCO come on top of this. See also [Capacity](scobasic.md#capacity) and [Prerequisites](prerequisites.md).

## SCO alone

The share of the cluster above that SCO itself uses. This is not the size of the cluster.

| | CPU (vCPU) | Memory (GB) |
|---|---|---|
| **Normal use** | 10 | 75 to 95 |
| **Plan for** | 25 | 130 |

- **Normal use** is what SCO used on two running platforms, measured over four days.
- **Plan for** is what to keep free for SCO: every part at its busy level at the same time, plus some memory headroom.

These are upper bounds. They were measured on larger SCO platforms, counting only the parts `scobasic` installs, so a cluster that runs only `scobasic` uses less, mostly memory.

### Storage

SCO creates volumes totalling about 490 GB, plus 75 GB for each organisation, so your storage must offer that much. About 100 GB of it holds data on a running platform. On thin-provisioned storage, such as Ceph, only the data takes up disk space.

## What each part uses

Busy use: the 95th percentile over four days, taking the higher of the two measured platforms. Storage is the size of the volumes each part creates.

| Component | CPU (vCPU) | Memory (GB) | Storage (GB) |
|---|---|---|---|
| Crossplane | 1.4 | 5.5 | – |
| Crossplane KCL function (note 1) | 15 | 20 | – |
| Other Crossplane functions | 0.4 | 0.8 | – |
| Crossplane providers | 1.1 | 13.2 | – |
| kcp | 0.4 | 9.7 | 48 |
| Console and API gateway | 0.1 | 0.7 | – |
| Multi Tenant Operator (note 2) | 1.9 | 24.3 | 38 |
| Keycloak (note 2) | 0.2 | 6.1 | 30 |
| OpenBao | 0.2 | 0.6 | 75 |
| Argo CD | 2.3 | 7.6 | – |
| Monitoring (note 2) | 1.0 | 12.5 | 300 |
| Other operators (note 3) | 1.0 | 11.6 | – |
| **Total** | **25** | **113** | **491** |

Notes:

1. **The KCL function** renders the platform's resources. Its CPU rises when the platform re-renders many resources at once, for example during an upgrade, and is low the rest of the time. Its memory is capped at about 20 GB by its default size.
1. **Upper bounds.** Monitoring and the Multi Tenant Operator each run a Prometheus that grows with the number of namespaces on the cluster. The measured platforms have 350 to 420 namespaces, more than a cluster that only runs SCO. They also run two Keycloak instances, where `scobasic` runs one. Expect less memory for these rows.
1. **Other operators:** cert-manager, External Secrets, backup (OADP), the STUN and TURN gateway, CloudNativePG, Reloader, group sync, RBAC, vertical pod autoscaler, volume expander, health checks and the cost and metrics relays. Each uses under 2 GB.

## Each extra organisation

Each organisation adds its own OpenBao: about 0.05 vCPU, 0.4 GB of memory and a 75 GB volume. A project adds nothing with the default settings.

## Optional features

These are off by default on `scobasic`. Turn them on in the `KubeStackConfig`.

| Feature | Turn on with | Memory | Storage | Each organisation adds |
|---|---|---|---|---|
| NetBird mesh | `meshPlatform.enabled: true` | 0.5 GB | 10 GB | 0.5 GB memory, 10 GB storage |
| Audit logs (needs OpenShift Data Foundation) | `audit.enabled: true` | 0.3 GB | – | 0.3 GB memory |

With the mesh on, each project's virtual machine mesh router adds under 0.1 GB. CPU use of both features is under 0.1 vCPU.

## Catalog-service infrastructure

What delivering the catalog services uses on the same cluster. It isn't SCO, so it's not in the figures above. On `scobasic` you provide this yourself, and you need OpenShift Virtualization only to offer virtual machines (see [Which variant are you installing?](prerequisites.md#which-variant-are-you-installing)).

| Component | CPU (vCPU) | Memory (GB) | Storage |
|---|---|---|---|
| OpenShift Virtualization | 0.3 | 10.0 | – |
| OpenShift Data Foundation | 8.3 | 55.6 | Raw disks for Ceph, sized to your workload |
| Local Storage Operator | 0.4 | 0.7 | – |
| NMState | 0.4 | 0.5 | – |

## How the figures were measured

- **Where:** two running SCO platforms, a staging and a development cluster, with 3 to 8 organisations and about 650 platform resources. Both run a larger variant than `scobasic`, with more namespaces and hosted clusters. Only the parts a default `scobasic` installation deploys are counted.
- **What:** actual use, not configured requests. CPU from `container_cpu_usage_seconds_total`, memory as working set (`container_memory_working_set_bytes`), storage as the default size of each volume a `scobasic` installation creates. Sampled every 10 minutes over 96 hours ending 4 December 2026.
- **Normal and busy:** the median and the 95th percentile over the window, per part, then added up.
- **The KCL function** runs larger on the measured platforms than on `scobasic`, so its memory is set to its `scobasic` cap. Its CPU is between the two measurements: about 10 vCPU on the staging cluster and 23 on the development cluster, which re-renders constantly.
