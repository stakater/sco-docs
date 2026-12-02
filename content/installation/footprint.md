# Resource footprint

How much CPU, memory and storage Stakater Cloud Orchestrator (SCO) needs on your cluster, for a default `scobasic` installation.

These figures are the overhead of SCO itself. Virtual machines and other workloads you run through SCO use their own resources on top of this.

## Summary

| | CPU (cores) | Memory (GiB) | Storage (GiB) |
|---|---|---|---|
| **Minimum:** what SCO reserves on the cluster | 18 | 38 | 563 |
| **Typical use** under load | 9 to 18 | 105 | 120 used |
| **Recommended** to plan for | 20 | 120 | 600 |

- **Minimum** is the total of the resource requests of SCO. Your cluster must have at least this much free, or the SCO pods can't be scheduled.
- **Typical use** is what SCO used on a running platform (95th percentile over four days). The CPU range depends on how much the platform is reconciling (note 1).
- **Recommended** covers the measured typical CPU and the measured peak memory, rounded up.

This is for SCO only. For the size of the whole cluster, including OpenShift itself and storage, see [Capacity](scobasic.md#capacity). For what the cluster must provide, see [Prerequisites](prerequisites.md).

## What each part uses

Typical use (95th percentile). CPU in cores, memory and storage in GiB. Storage is the size of the persistent volumes to provision. A dash means none.

| Component | CPU | Memory | Storage |
|---|---|---|---|
| Crossplane core | 1.4 | 5.5 | – |
| Crossplane KCL function (note 1) | up to 9 | up to 20 | – |
| Other Crossplane functions | 0.4 | 0.7 | – |
| Crossplane providers: AWS, Helm, Kubernetes, Keycloak and Vault | 1.0 | 12.3 | – |
| kcp and its operator | 0.4 | 9.4 | 48 |
| Console and API gateway | 0.0 | 0.3 | – |
| Multi Tenant Operator, with its Prometheus, OpenCost and PostgreSQL, and the Template Operator (note 2) | 1.6 | 22.5 | 80 |
| Keycloak, SCO and public instances | 0.2 | 6.2 | 60 |
| OpenBao | 0.2 | 0.5 | 75 |
| STUN and TURN gateway | 0.0 | 0.2 | – |
| Argo CD | 2.3 | 6.1 | – |
| cert-manager and cert-utils | 0.0 | 1.8 | – |
| External Secrets | 0.1 | 1.4 | – |
| Cost authorisation and metrics relay | 0.0 | 0.1 | – |
| Backup (OADP) | 0.0 | 1.3 | – |
| Monitoring: user-workload monitoring, Alertmanager, Cluster Observability Operator, Pushgateway and the logging operator (note 2) | 1.0 | 11.8 | 300 |
| Other operators: CloudNativePG, patch, Reloader, group sync, RBAC, vertical pod autoscaler, volume expander and storage health checks | 0.3 | 5.0 | – |
| **Total** | **9 to 18** | **105** | **563** |

Notes:

1. **The KCL function** renders the platform's resources. Its CPU grows with how much the platform is reconciling: up to about 9 cores while managing about 650 resources. Its memory follows its limit, not its load: 3 replicas with an 8 GiB limit each, so up to about 20 GiB.
1. **The Prometheus instances** in the Multi Tenant Operator and in monitoring grow with the number of namespaces and metrics on the cluster. The measured cluster has more of both than a cluster dedicated to SCO, so these figures are an upper bound.

## Each extra organisation

Each organisation adds its own OpenBao instance and authorisation relay: about 0.05 CPU cores, 0.3 GiB of memory and a 75 GiB volume. With the default settings, a project adds nothing on the cluster.

## Optional features

These are off by default on `scobasic`.

| Feature | Turn on with | CPU | Memory | Storage | Each organisation adds | Each project adds |
|---|---|---|---|---|---|---|
| NetBird mesh | `meshPlatform.enabled: true` | 0.0 | 0.6 | 10 | 0.4 GiB memory, 10 GiB storage | a virtual machine mesh router, under 0.1 GiB |
| Audit pipeline (needs OpenShift Data Foundation) | `audit.enabled: true` | 0.0 | 0.3 | – | 0.2 GiB memory | – |

## Catalog-service infrastructure

What delivering the catalog services uses on the same cluster. It's listed separately because it isn't SCO overhead. On `scobasic` you provide this yourself, and you need OpenShift Virtualization only to offer virtual machines (see [Which variant are you installing?](prerequisites.md#which-variant-are-you-installing)).

| Component | CPU | Memory | Storage |
|---|---|---|---|
| OpenShift Virtualization | 0.3 | 10.0 | – |
| OpenShift Data Foundation | 8.3 | 55.6 | Raw disks for Ceph, sized to your workload |
| Local Storage Operator | 0.4 | 0.7 | – |
| NMState | 0.4 | 0.5 | – |

## Details

### How the figures were measured

- **Cluster:** a staging cluster that runs SCO alongside other platform work. Only the components a default `scobasic` installation deploys are counted.
- **Window:** 96 hours, sampled every 10 minutes, ending 30 November 2026.
- **Load:** 8 organisations, 9 projects and about 650 platform resources.
- **CPU:** `node_namespace_pod_container:container_cpu_usage_seconds_total:sum_irate`, added up per workload.
- **Memory:** working set (`container_memory_working_set_bytes`), added up per workload.
- **Percentiles and peak:** `quantile_over_time` and `max_over_time` over the window for each workload, then added up.
- **Requests and limits:** as configured during the window. For Argo CD and the KCL function they are the `scobasic` defaults (note 3).
- **Storage:** the requested size of each persistent volume claim, and the bytes used on it (`kubelet_volume_stats_used_bytes`).

### Full measurements

CPU in cores, memory and storage in GiB. A dash means not set. A `+` after a limit means some containers in that row set a request but no limit, so the real ceiling is higher.

| Component | CPU p50 / p95 / peak | CPU request / limit | Memory p50 / p95 / peak | Memory request / limit | Storage requested / used |
|---|---|---|---|---|---|
| Crossplane core | 0.95 / 1.41 / 2.00 | 0.40 / 2.10+ | 4.8 / 5.5 / 6.5 | 1.4 / 7.5 | – |
| Crossplane KCL function (note 1) | see note 1 | 1.50 / 24.0 | up to about 20 | 3.0 / 24.0 | – |
| Other Crossplane functions | 0.25 / 0.41 / 0.65 | – | 0.6 / 0.7 / 0.9 | – | – |
| Crossplane providers | 0.70 / 0.99 / 1.29 | – | 11.8 / 12.3 / 12.8 | – | – |
| kcp and its operator | 0.25 / 0.38 / 0.52 | 2.42 / 20.9 | 9.2 / 9.4 / 9.7 | 3.2 / 46.5 | 48 / 1.1 |
| Console and API gateway | 0.00 / 0.00 / 0.01 | 1.25 / 2.50 | 0.3 / 0.3 / 0.4 | 1.2 / 8.5 | – |
| Multi Tenant Operator and Template Operator | 0.42 / 1.57 / 4.43 | 2.10 / 32.5+ | 17.6 / 22.5 / 27.4 | 2.2 / 55.2 | 80 / 14.4 |
| Keycloak (note 4) | 0.15 / 0.17 / 0.32 | 0.60 / 1.40 | 5.9 / 6.2 / 6.2 | 10.9 / 10.9 | 60 / 3.6 |
| OpenBao | 0.15 / 0.16 / 0.16 | 0.06 / 1.80 | 0.5 / 0.5 / 0.5 | 0.6 / 1.9 | 75 / 0.1 |
| STUN and TURN gateway | 0.00 / 0.00 / 0.01 | 0.75 / 3.00 | 0.2 / 0.2 / 0.2 | 0.2 / 1.0 | – |
| Argo CD (note 3) | 1.36 / 2.33 / 3.95 | 4.15 / 5.85 | 4.5 / 6.1 / 11.1 | 10.8 / 22.2 | – |
| cert-manager and cert-utils | 0.01 / 0.03 / 0.06 | 0.20 / – | 1.8 / 1.8 / 1.9 | – | – |
| External Secrets | 0.04 / 0.14 / 0.22 | – | 1.4 / 1.4 / 1.5 | – | – |
| Cost authorisation and metrics relay | 0.00 / 0.00 / 0.00 | 0.02 / 1.00 | 0.1 / 0.1 / 0.1 | 0.1 / 0.2 | – |
| Backup (note 5) | 0.01 / 0.03 / 0.05 | 3.06 / 1.10+ | 1.3 / 1.3 / 1.3 | 1.2 / 1.3+ | – |
| Monitoring | 0.81 / 0.97 / 2.97 | 0.36 / 1.45+ | 10.9 / 11.8 / 12.9 | 1.0 / 1.9+ | 300 / 100.4 |
| Other operators | 0.07 / 0.29 / 0.62 | 1.61 / 2.24+ | 4.7 / 5.0 / 6.0 | 2.6 / 12.5+ | – |
| **Total** | **9 to 18 at p95** | **18.5 / 99.8+** | **105 at p95, about 120 at peak** | **38.5 / 193.6+** | **563 / 120** |

More notes:

- **Note 3, Argo CD.** CPU and memory use are measured. Requests and limits are the `scobasic` defaults: the application controller requests 1 core and 5 GiB, with a limit of 2 cores and 16 GiB.
- **Note 4, Keycloak.** On the measured cluster a wider platform instance stands in for the SCO instance, which serves only SCO sign-in, so treat this row as an upper bound.
- **Note 5, Backup.** The OADP node agent runs on every node, so its share grows with the number of nodes.

Not measured, because it did not run on the measured cluster: the NetBird operator, which a `scobasic` installation deploys even with the mesh turned off. OpenShift's own ingress routers count as OpenShift, not SCO.

### Compared with the Capacity section

[Capacity](scobasic.md#capacity) gives about 15 CPU and 39 GB of requests for the SCO platform, measured on a dedicated three-node cluster. This page's minimum is about 18 CPU and 38 GiB. The two were measured on different clusters, with different versions and loads. For planning, take the higher figure of each.
