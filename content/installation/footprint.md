# Resource footprint

How much CPU, memory and storage Stakater Cloud Orchestrator (SCO) needs on your cluster, for a default `scobasic` installation, measured on a cluster that runs `scobasic`.

## Summary

What to keep free on the cluster for SCO:

| | CPU (vCPU) | Memory (GB) |
|---|---|---|
| **Minimum** | 20 | 40 |
| **Recommended** | 24 | 64 |

- **Minimum** is what the SCO pods request. The scheduler places pods by their requests, so below this some SCO pods will not start. Part of it grows with the number of nodes: the figures come from an eight-node cluster, and on three nodes the minimum is about 17 vCPU (see note 4).
- **Recommended** covers every part at its peak at the same time, for example during an upgrade, with headroom: the larger of the requested and peak figures below, plus 25%, rounded up to whole steps of 4 vCPU and 8 GB.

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

SCO creates volumes totalling about 220 GiB, plus 75 GiB for each organisation, so your storage must offer that much. A fresh installation writes about 4 GiB of it (see [Volume use](#volume-use)). On thin-provisioned storage, such as Ceph, only the data written takes up disk space.

### Control-plane nodes

SCO also adds load to the cluster's API server, which runs on the control-plane nodes, not on the workers where the SCO pods run. Installing SCO raised the memory of each API server instance from about 1.5 GB to about 9 GB, and it stayed there.

Red Hat's minimum control-plane node of 4 vCPU and 16 GB leaves too little room for that next to etcd and the other control-plane services. Size each of the three control-plane nodes like this:

| | CPU (vCPU) | Memory (GB) |
|---|---|---|
| **Minimum** | 8 | 32 |
| **Recommended** | 8 | 48 |

With 32 GB the control plane runs, but with little memory to spare. If one control-plane node fails or restarts, the other two take over its work and need free memory for it. The recommended size leaves room for that.

etcd also needs fast storage. Slow or stalled disk writes on the control-plane nodes make the API slow or briefly unavailable, whatever their CPU and memory. Use low-latency SSD or NVMe storage for them.

On a compact three-node cluster, where the control-plane nodes also run SCO, add this to the figures in the summary.

## What each part uses

Busy use (the 95th percentile over four days) next to what each part requests. Storage is the size of the volumes each part creates.

| Component | Busy CPU (vCPU) | Busy memory (GB) | Requested CPU (vCPU) | Requested memory (GB) | Storage (GiB) |
|---|---|---|---|---|---|
| Crossplane | 0.4 | 1.8 | 0.3 | 1.3 | – |
| Crossplane KCL function (note 1) | 1.2 | 8.5 | 1.5 | 3.2 | – |
| Other Crossplane functions | 0.1 | 0.3 | – | – | – |
| Crossplane providers | 0.9 | 1.2 | – | – | – |
| kcp | 0.4 | 5.0 | 2.4 | 3.4 | 48 |
| Console and API gateway | < 0.1 | < 0.1 | 1.2 | 1.3 | – |
| Multi Tenant Operator | 0.4 | 3.7 | 2.0 | 1.1 | 38 |
| Keycloak, two instances (note 2) | 0.5 | 3.4 | 0.6 | 11.7 | 60 |
| OpenBao | 0.1 | 0.3 | – | – | 75 |
| STUN and TURN gateway | < 0.1 | 0.1 | 0.8 | 0.2 | – |
| Argo CD | 0.8 | 5.6 | 3.5 | 9.7 | – |
| Backup (OADP) (note 4) | < 0.1 | 0.4 | 5.1 | 1.4 | – |
| Other operators (note 3) | 0.3 | 4.2 | 1.6 | 3.0 | – |
| **Total** | **5** | **35** | **19** | **36** | **221** |

A dash in a requests column means the part sets no request. Busy figures are added per part, so the total is slightly higher than the busy use of the whole.

Notes:

1. **The KCL function** renders the platform's resources. Its CPU and memory rise when the platform re-renders many resources at once, for example during an upgrade: it peaked at 2 vCPU and 16 GB in the window. It runs three replicas, each limited to 8 vCPU and 8 GiB.
1. **Keycloak:** `scobasic` runs two instances, one for the SCO console and one for public sign-in, each with a three-replica Postgres of 3 × 10 GiB.
1. **Other operators:** cert-manager, cert-utils, External Secrets, logging and observability operators, CloudNativePG, Reloader, group sync, RBAC, vertical pod autoscaler, volume expander, health checks, the patch operator and the cost and metrics relays. Each uses under 2 GB.
1. **Backup (OADP)** runs a node agent on every node, which requests 0.5 vCPU and 128 MiB each and uses almost nothing while no backup runs. On the eight-node measurement cluster that is 4 of the 5.1 vCPU. On three nodes OADP requests about 2.6 vCPU.

### Limits

The most each part may use, as set in its pods. Parts marked * have some containers with no limit, which can use more; parts with no limit at all show "none". There is no total, because those parts are not capped.

| Component | CPU limit (vCPU) | Memory limit (GB) |
|---|---|---|
| Crossplane | 2.1 | 7.0 |
| Crossplane KCL function | 24 | 25.8 |
| Other Crossplane functions | none | none |
| Crossplane providers | none | none |
| kcp | 20.9 * | 49.9 * |
| Console and API gateway | 2.5 | 9.1 |
| Multi Tenant Operator | 38.5 * | 42.8 * |
| Keycloak, two instances | 1.4 * | 11.7 * |
| OpenBao | none | none |
| STUN and TURN gateway | 3.0 | 1.1 |
| Argo CD | 5.1 * | 22.0 * |
| Backup (OADP) | 1.2 * | 0.7 * |
| Other operators | 3.6 * | 14.1 * |

### Volume use

How much of each volume a fresh installation has written, a few hours after installing. Use grows with the number of users, organisations and resources.

| Component | Volumes (GiB) | Written (GiB) |
|---|---|---|
| kcp | 48 | not measured, see below |
| Multi Tenant Operator | 38 | 0.2, see below |
| Keycloak, two instances | 60 | 3.6 |
| OpenBao | 75 | 0.1 |
| Each organisation's OpenBao | 75 | under 0.1 |

- **kcp** stores its data in etcd, whose container offers no way to read the volume's use without changing the cluster.
- **Multi Tenant Operator:** its cost database grows by about 0.4 to 0.8 GiB a day on larger SCO platforms and keeps no history limit, which is why its volume is 30 GiB.

## Each extra organisation

Measured with three organisations, each with two projects, three users and one group, while a user was added every ten minutes and removed five minutes later:

| Each organisation adds | CPU (vCPU) | Memory (GB) |
|---|---|---|
| Normal use (median) | 0.5 | 0.7 |
| Busy (95th percentile) | 0.8 | 2.9 |

Of that, the organisation's own OpenBao uses about 0.1 vCPU and 0.3 GB, and kcp about 0.25 GB. Most of the rest is the platform reconciling the organisation's projects, users and groups, so it rises while they change. Each organisation also adds 75 GiB of volumes. A project adds no running parts with the default settings.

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
- **Limits, volume sizes and volume use:** read on 8 December 2026 from a fresh `scobasic` installation with the same settings, one release later: limits from the running pods' specifications, use with `df` inside each pod that mounts a volume. Its requests matched the first cluster's part for part. Its Multi Tenant Operator volume uses the newer 30 GiB default.
- **Normal, busy and peak:** the median, the 95th percentile and the maximum over the window, per part, then added up.
- **Each extra organisation:** on the second cluster on 11 December 2026. Three organisations were added to the idle installation and held for an hour, and the SCO parts were compared with a 20-minute idle window just before. The first and last 5 minutes of each window are left out.
- **Control-plane nodes:** the API server's memory on that cluster before and after SCO was installed, and on a second cluster that runs SCO. Its control plane is hosted elsewhere, so only the API server is counted, not etcd or the other control-plane services.
