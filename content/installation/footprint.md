# Resource footprint

What a `scobasic` installation of Stakater Cloud Orchestrator (SCO) runs on your cluster, and the CPU, memory and storage each part uses.

The figures are measured on a running platform, not taken from resource requests, except where a row says otherwise. Use them to plan capacity before you install. See [Prerequisites](prerequisites.md) for what the cluster must provide.

## How the figures were measured

- **Cluster:** a staging cluster that runs SCO alongside other platform work. Only the components a `scobasic` installation deploys are counted. Everything else on that cluster is left out.
- **Window:** 96 hours, sampled every 10 minutes, ending 30 November 2026.
- **Load during the window:** 9 organisations, 9 projects and about 650 platform resources.
- **CPU:** `node_namespace_pod_container:container_cpu_usage_seconds_total:sum_irate`, added up per workload.
- **Memory:** working set (`container_memory_working_set_bytes`), added up per workload.
- **p50, p95 and peak:** `quantile_over_time` and `max_over_time` over the window for each workload, then added up for each row.
- **Requests and limits:** as configured during the window.
- **Storage:** the requested size of each persistent volume claim (PVC), and the bytes used on it (`kubelet_volume_stats_used_bytes`).

## SCO control plane

CPU is in cores, memory and storage in GiB. A dash means the value is not set.

| Component | CPU p50 / p95 / peak | CPU request / limit | Memory p50 / p95 / peak | Memory request / limit | PVC requested / used |
|---|---|---|---|---|---|
| Crossplane core | 0.95 / 1.41 / 2.00 | 0.40 / 2.10 | 4.8 / 5.5 / 6.5 | 1.4 / 7.5 | – |
| Crossplane KCL function (note 1) | see note 1 | 1.50 / 24.0 | up to about 20 | 3.0 / 24.0 | – |
| Other Crossplane functions | 0.25 / 0.41 / 0.65 | – | 0.7 / 0.8 / 1.0 | – | – |
| Crossplane providers: AWS, Helm, Kubernetes, Keycloak, Vault, NetBird | 0.71 / 1.00 / 1.31 | – | 12.0 / 12.6 / 13.0 | – | – |
| kcp and its operator | 0.25 / 0.38 / 0.52 | 2.42 / 20.9 | 9.2 / 9.4 / 9.7 | 3.2 / 46.5 | 48 / 1.1 |
| Console and API gateway | 0.00 / 0.00 / 0.01 | 1.25 / 2.50 | 0.3 / 0.3 / 0.4 | 1.2 / 8.5 | – |
| Multi Tenant Operator, with its Prometheus, OpenCost and PostgreSQL (note 2) | 0.42 / 1.57 / 4.43 | 2.40 / 38.5 | 17.7 / 22.6 / 27.5 | 2.2 / 61.2 | 80 / 14.4 |
| Keycloak, platform and public instances | 0.15 / 0.17 / 0.32 | 0.60 / 1.40 | 5.9 / 6.2 / 6.2 | 10.9 / 10.9 | 60 / 3.6 |
| OpenBao, platform instance | 0.15 / 0.16 / 0.16 | 0.06 / 1.80 | 0.5 / 0.5 / 0.5 | 0.6 / 1.9 | 75 / 0.1 |
| NetBird mesh and STUNner | 0.01 / 0.02 / 0.03 | 1.05 / 4.50 | 0.5 / 0.6 / 0.7 | 0.6 / 2.2 | 10 / 0.6 |
| Argo CD (note 3) | 1.36 / 2.33 / 3.95 | 4.15 / 7.85 | 4.5 / 6.1 / 11.1 | 13.8 / 38.2 | – |
| cert-manager and cert-utils | 0.01 / 0.03 / 0.06 | 0.20 / – | 1.8 / 1.8 / 1.9 | – | – |
| External Secrets | 0.04 / 0.14 / 0.22 | – | 1.4 / 1.4 / 1.5 | – | – |
| Audit pipeline, cost authorisation and metrics relay | 0.00 / 0.00 / 0.01 | 0.27 / 1.00 | 0.4 / 0.4 / 0.5 | 0.7 / 1.4 | – |
| Backup (OADP) | 0.01 / 0.03 / 0.05 | 3.06 / 1.10 | 1.3 / 1.3 / 1.3 | 1.2 / 1.3 | – |
| Monitoring: user-workload monitoring, Alertmanager, Cluster Observability Operator, Pushgateway and the logging operator (note 2) | 0.81 / 0.97 / 2.97 | 0.36 / 1.45 | 10.9 / 11.8 / 12.9 | 1.0 / 1.9 | 300 / 100.4 |
| Other operators: CloudNativePG, patch, Reloader, group sync, RBAC, vertical pod autoscaler, volume expander and health checks | 0.07 / 0.29 / 0.62 | 1.61 / 2.24 | 4.7 / 5.0 / 6.0 | 2.6 / 12.5 | – |
| **Total** | **about 9–18 at p95** | **about 19 / 110** | **about 107 at p95** | **about 39 / 218** | **573 / 120** |

Not measured, because they did not run on the measured cluster: the Thanos query and receive components, external-dns and the cluster health inspector. Their charts set no resource requests.

Notes:

1. **The KCL function's memory follows its limit, not its load.** Each replica restarts itself when it reaches 85% of its memory limit. A `scobasic` installation runs 3 replicas, each with a 1 GiB request and an 8 GiB limit, so plan for up to about 20 GiB in total. Its CPU depends on how much the platform is reconciling: up to about 9 cores at p95 under the measured load, which is the upper end of the total CPU range.
1. **The Prometheus instances grow with your cluster.** The Multi Tenant Operator's Prometheus and user-workload monitoring grow with the number of namespaces and metric series. The measured cluster has more of both than a cluster dedicated to SCO would, so treat these rows as an upper bound.
1. **Argo CD's application controller** requests 1 core and 5 GiB on `scobasic`, with a limit of 2 cores and 16 GiB.

## Each extra organisation and project

| Each extra | CPU p95 | CPU request | Memory p95 | Memory request | PVC requested / used |
|---|---|---|---|---|---|
| Organisation: its mesh, OpenBao, audit and authorisation relay | 0.07 | 0.57 | 0.8 | 1.3 | 76 / 0.6 |
| Project: its virtual machine mesh router | 0.00 | 0.06 | 0.03 | 0.07 | 0.1 / 0.0 |

These are averages over the 9 organisations and 9 projects present during the window.

## Catalog-service infrastructure

What the catalog services need, shown separately because it isn't SCO overhead. On `scobasic` you provide this infrastructure yourself (see [Which variant are you installing?](prerequisites.md#which-variant-are-you-installing)). These figures come from the same cluster and show what it typically uses.

| Component | CPU p50 / p95 | CPU request | Memory p50 / p95 | Memory request | Storage |
|---|---|---|---|---|---|
| OpenShift Virtualization | 0.13 / 0.30 | 1.36 | 9.6 / 10.0 | 6.4 | – |
| OpenShift Data Foundation | 5.44 / 8.30 | 20.9 | 47.4 / 55.6 | 63.0 | Raw disks for Ceph, sized to your workload |
| Local Storage Operator | 0.14 / 0.36 | 0.13 | 0.7 / 0.7 | 0.5 | – |
| NMState | 0.22 / 0.37 | 0.45 | 0.4 / 0.5 | 0.5 | – |
