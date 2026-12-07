# Resource footprint

How much CPU, memory and storage Stakater Cloud Orchestrator (SCO) needs on your cluster, for a default `scobasic` installation, measured on a cluster that runs `scobasic`.

## Summary

What to keep free on the cluster for SCO:

| | CPU (vCPU) | Memory (GB) |
|---|---|---|
| **Minimum** | 20 | 40 |
| **Recommended** | 24 | 64 |

- **Minimum** is what the SCO pods request. The scheduler places pods by their requests, so below this some SCO pods will not start.
- **Recommended** covers every part at its peak at the same time, for example during an upgrade, with headroom.

Measured over four days on a cluster that runs `scobasic`:

| | CPU (vCPU) | Memory (GB) |
|---|---|---|
| Requested | 19 | 36 |
| Normal use (median) | 3.5 | 28 |
| Busy (95th percentile) | 5 | 35 |
| Peak (every part at its maximum) | 9 | 46 |

This is SCO alone. The cluster also runs OpenShift itself, and the hosted clusters, virtual machines and other workloads you provide through SCO. Size those from Red Hat's requirements and your own workload. As an example, a three-node lab that runs SCO plus a few hosted clusters and virtual machines uses 3 × 32 vCPU / 128 GB.

`scobasic` does not install storage; your cluster provides it.

### Storage

SCO creates volumes totalling about 200 GiB, plus 75 GiB for each organisation, so your storage must offer that much. On thin-provisioned storage, such as Ceph, only the data written takes up disk space.

## What each part uses

Busy use (the 95th percentile over four days) next to what each part requests. Storage is the size of the volumes each part creates.

| Component | Busy CPU (vCPU) | Busy memory (GB) | Requested CPU (vCPU) | Requested memory (GB) | Storage (GiB) |
|---|---|---|---|---|---|
| Crossplane | 0.4 | 1.8 | – | – | – |
| Crossplane KCL function (note 1) | 1.2 | 8.5 | – | – | – |
| Other Crossplane functions | 0.1 | 0.3 | – | – | – |
| Crossplane providers | 0.9 | 1.2 | 1.9 | 4.5 | – |
| kcp | 0.4 | 5.0 | 2.4 | 3.4 | 48 |
| Console and API gateway | < 0.1 | < 0.1 | 1.2 | 1.3 | – |
| Multi Tenant Operator | 0.4 | 3.7 | 2.0 | 1.1 | 16 |
| Keycloak, two instances (note 2) | 0.5 | 3.4 | 0.6 | 11.7 | 60 |
| OpenBao | 0.1 | 0.3 | – | – | 75 |
| STUN and TURN gateway | < 0.1 | 0.1 | 0.8 | 0.2 | – |
| Argo CD | 0.8 | 5.6 | 3.5 | 9.7 | – |
| Backup (OADP) | < 0.1 | 0.4 | 5.1 | 1.4 | – |
| Other operators (note 3) | 0.3 | 4.2 | 1.6 | 3.0 | – |
| **Total** | **5** | **35** | **19** | **36** | **199** |

A dash in a requests column means the part sets no request. Busy figures are added per part, so the total is slightly higher than the busy use of the whole.

Notes:

1. **The KCL function** renders the platform's resources. Its CPU and memory rise when the platform re-renders many resources at once, for example during an upgrade: it peaked at 2 vCPU and 16 GB in the window. Its memory is capped at about 20 GB by its default size.
1. **Keycloak:** `scobasic` runs two instances, one for the SCO console and one for public sign-in, each with a three-replica Postgres of 3 × 10 GiB.
1. **Other operators:** cert-manager, cert-utils, External Secrets, logging and observability operators, CloudNativePG, Reloader, group sync, RBAC, vertical pod autoscaler, volume expander, health checks, the patch operator and the cost and metrics relays. Each uses under 2 GB.

## Each extra organisation

Each organisation adds its own OpenBao: about 0.1 vCPU, 0.3 GB of memory and 75 GiB of volumes. A project adds nothing with the default settings.

## Optional features

These are off by default on `scobasic`. Turn them on in the `KubeStackConfig`. Their figures were measured on larger SCO platforms.

| Feature | Turn on with | Memory | Storage | Each organisation adds |
|---|---|---|---|---|
| NetBird mesh | `meshPlatform.enabled: true` | 0.5 GB | 10 GB | 0.5 GB memory, 10 GB storage |
| Audit logs (needs OpenShift Data Foundation) | `audit.enabled: true` | 0.3 GB | – | 0.3 GB memory |

With the mesh on, each project's virtual machine mesh router adds under 0.1 GB. CPU use of both features is under 0.1 vCPU.

## Catalog-service infrastructure

What delivering the catalog services uses on the same cluster. It isn't SCO, so it's not in the figures above. On `scobasic` you provide this yourself. You need OpenShift Virtualization to offer virtual machines and OpenShift clusters. These figures were measured on larger SCO platforms (see [Which variant are you installing?](prerequisites.md#which-variant-are-you-installing)).

| Component | CPU (vCPU) | Memory (GB) | Storage |
|---|---|---|---|
| OpenShift Virtualization | 0.3 | 10.0 | – |
| OpenShift Data Foundation | 8.3 | 55.6 | Raw disks for Ceph, sized to your workload |
| Local Storage Operator | 0.4 | 0.7 | – |
| NMState | 0.4 | 0.5 | – |

## How the figures were measured

- **Where:** a cluster that runs a default `scobasic` installation, with three organisations, the mesh and audit logs off, and its OpenShift control plane hosted elsewhere. Only the SCO parts are counted, not OpenShift's own pods.
- **What:** CPU from `container_cpu_usage_seconds_total`, memory as working set (`container_memory_working_set_bytes`), requests from `kube_pod_container_resource_requests` for running pods, and storage as the size of each volume. Sampled every 10 minutes over 96 hours ending 7 December 2026.
- **Normal, busy and peak:** the median, the 95th percentile and the maximum over the window, per part, then added up.
