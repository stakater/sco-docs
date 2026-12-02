# Resource footprint

What a default `scobasic` installation of Stakater Cloud Orchestrator (SCO) runs on your cluster, and the CPU, memory and storage each part uses. Optional features are listed separately, with their own figures.

The figures are measured on a running platform, not taken from resource requests, except where a row says otherwise. Use them to plan capacity before you install. See [Prerequisites](prerequisites.md) for what the cluster must provide, and [Capacity](scobasic.md#capacity) for whole-cluster sizing.

## How the figures were measured

- **Cluster:** a staging cluster that runs SCO alongside other platform work. Only the components a default `scobasic` installation deploys are counted. Everything else on that cluster is left out.
- **Window:** 96 hours, sampled every 10 minutes, ending 30 November 2026.
- **Load during the window:** 8 organisations, 9 projects and about 650 platform resources.
- **CPU:** `node_namespace_pod_container:container_cpu_usage_seconds_total:sum_irate`, added up per workload.
- **Memory:** working set (`container_memory_working_set_bytes`), added up per workload.
- **p50, p95 and peak:** `quantile_over_time` and `max_over_time` over the window for each workload, then added up for each row.
- **Requests and limits:** as configured during the window, except where a note gives the `scobasic` default instead.
- **Storage:** the requested size of each persistent volume claim (PVC), and the bytes used on it (`kubelet_volume_stats_used_bytes`).

## SCO control plane

What a `scobasic` installation deploys with its default settings. CPU is in cores, memory and storage in GiB. A dash means the value is not set. A `+` after a limit means some containers in that row set a request but no limit, so their real ceiling is higher than the figure shown.

| Component | CPU p50 / p95 / peak | CPU request / limit | Memory p50 / p95 / peak | Memory request / limit | PVC requested / used |
|---|---|---|---|---|---|
| Crossplane core | 0.95 / 1.41 / 2.00 | 0.40 / 2.10+ | 4.8 / 5.5 / 6.5 | 1.4 / 7.5 | – |
| Crossplane KCL function (note 1) | see note 1 | 1.50 / 24.0 | up to about 20 | 3.0 / 24.0 | – |
| Other Crossplane functions | 0.25 / 0.41 / 0.65 | – | 0.6 / 0.7 / 0.9 | – | – |
| Crossplane providers: AWS, Helm, Kubernetes, Keycloak and Vault | 0.70 / 0.99 / 1.29 | – | 11.8 / 12.3 / 12.8 | – | – |
| kcp and its operator | 0.25 / 0.38 / 0.52 | 2.42 / 20.9 | 9.2 / 9.4 / 9.7 | 3.2 / 46.5 | 48 / 1.1 |
| Console and API gateway | 0.00 / 0.00 / 0.01 | 1.25 / 2.50 | 0.3 / 0.3 / 0.4 | 1.2 / 8.5 | – |
| Multi Tenant Operator, with its Prometheus, OpenCost and PostgreSQL, and the Template Operator (note 2) | 0.42 / 1.57 / 4.43 | 2.10 / 32.5+ | 17.6 / 22.5 / 27.4 | 2.2 / 55.2 | 80 / 14.4 |
| Keycloak, SCO and public instances (note 3) | 0.15 / 0.17 / 0.32 | 0.60 / 1.40 | 5.9 / 6.2 / 6.2 | 10.9 / 10.9 | 60 / 3.6 |
| OpenBao, platform instance | 0.15 / 0.16 / 0.16 | 0.06 / 1.80 | 0.5 / 0.5 / 0.5 | 0.6 / 1.9 | 75 / 0.1 |
| STUN and TURN gateway for the mesh, deployed even with the mesh turned off | 0.00 / 0.00 / 0.01 | 0.75 / 3.00 | 0.2 / 0.2 / 0.2 | 0.2 / 1.0 | – |
| Argo CD (note 4) | 1.36 / 2.33 / 3.95 | 4.15 / 5.85 | 4.5 / 6.1 / 11.1 | 10.8 / 22.2 | – |
| cert-manager and cert-utils | 0.01 / 0.03 / 0.06 | 0.20 / – | 1.8 / 1.8 / 1.9 | – | – |
| External Secrets | 0.04 / 0.14 / 0.22 | – | 1.4 / 1.4 / 1.5 | – | – |
| Cost authorisation and metrics relay | 0.00 / 0.00 / 0.00 | 0.02 / 1.00 | 0.1 / 0.1 / 0.1 | 0.1 / 0.2 | – |
| Backup (OADP, note 5) | 0.01 / 0.03 / 0.05 | 3.06 / 1.10+ | 1.3 / 1.3 / 1.3 | 1.2 / 1.3+ | – |
| Monitoring: user-workload monitoring, Alertmanager, Cluster Observability Operator, Pushgateway and the logging operator (note 2) | 0.81 / 0.97 / 2.97 | 0.36 / 1.45+ | 10.9 / 11.8 / 12.9 | 1.0 / 1.9+ | 300 / 100.4 |
| Other operators: CloudNativePG, patch, Reloader, group sync, RBAC, vertical pod autoscaler, volume expander and storage health checks | 0.07 / 0.29 / 0.62 | 1.61 / 2.24+ | 4.7 / 5.0 / 6.0 | 2.6 / 12.5+ | – |
| **Total** | **about 9–18 at p95** | **about 18 / at least 100** | **about 105 at p95** | **about 38 / at least 194** | **563 / 120** |

The lower end of the CPU range leaves out the KCL function. The upper end adds what it used under the measured load (note 1).

Not measured, because they did not run on the measured cluster: the NetBird operator, which a `scobasic` installation deploys even with the mesh turned off. The OpenShift ingress routers are counted as part of OpenShift, not SCO.

Notes:

1. **The KCL function's memory follows its limit, not its load.** Each replica restarts itself when it reaches 85% of its memory limit. A `scobasic` installation runs 3 replicas, each with a 500m CPU and 1 GiB request and an 8 core and 8 GiB limit, so plan for up to about 20 GiB in total. Its CPU depends on how much the platform is reconciling: about 9 cores at p95 under the measured load.
1. **The Prometheus instances grow with your cluster.** The Multi Tenant Operator's Prometheus and user-workload monitoring grow with the number of namespaces and metric series. The measured cluster has more of both than a cluster dedicated to SCO would, so treat these rows as an upper bound.
1. **Keycloak.** On the measured cluster, a wider platform instance stands in for the SCO instance, which serves only SCO sign-in. Treat this row as an upper bound.
1. **Argo CD.** CPU and memory use are measured. Requests and limits are the `scobasic` defaults: the application controller requests 1 core and 5 GiB, with a limit of 2 cores and 16 GiB.
1. **Backup.** The OADP node agent runs on every node, so its share grows with the number of nodes.

Plan from the measured usage, not the requests. Some components, such as Crossplane core and the Multi Tenant Operator, use well above what they request.

## Each extra organisation and project

| Each extra | CPU p95 | CPU request | Memory p95 | Memory request | PVC requested / used |
|---|---|---|---|---|---|
| Organisation: its OpenBao instance and authorisation relay | 0.05 | 0.04 | 0.3 | 0.25 | 75 / 0.1 |
| Project | – | – | – | – | – |

These are averages over the 8 organisations present during the window. With the default settings a project adds no workloads of its own on the cluster. The optional features below add more per organisation and per project.

## Optional features

These are off by default on `scobasic`. Each one adds the figures below to the control plane and to each organisation or project.

| Feature | Turned on with | CPU p50 / p95 / peak | CPU request / limit | Memory p50 / p95 / peak | Memory request / limit | PVC requested / used |
|---|---|---|---|---|---|---|
| NetBird mesh: management, signal and relay servers, dashboard, database, router and its Crossplane provider | `meshPlatform.enabled: true` | 0.03 / 0.04 / 0.05 | 0.30 / 1.50 | 0.5 / 0.6 / 0.7 | 0.3 / 1.2 | 10 / 0.6 |
| Audit pipeline | `audit.enabled: true` (needs OpenShift Data Foundation) | 0.00 / 0.00 / 0.00 | 0.25 / – | 0.3 / 0.3 / 0.3 | 0.6 / 1.1 | – |

| Each extra, with the feature on | CPU p95 | CPU request | Memory p95 | Memory request | PVC requested / used |
|---|---|---|---|---|---|
| Organisation: its mesh (mesh on) | 0.02 | 0.31 | 0.4 | 0.3 | 10 / 0.6 |
| Organisation: its audit components (audit on) | 0.00 | 0.30 | 0.2 | 0.9 | – |
| Project: its virtual machine mesh router (mesh on) | 0.00 | 0.06 | 0.03 | 0.07 | 0.1 / 0.0 |

The organisation figures are averages over 8 organisations, and the project figure over 9 projects.

## Catalog-service infrastructure

What the catalog services can use, shown separately because it isn't SCO overhead. On `scobasic` you provide this infrastructure yourself: you need OpenShift Virtualization only to offer virtual machines (see [Which variant are you installing?](prerequisites.md#which-variant-are-you-installing)). These figures come from the same cluster and show what it typically uses there.

| Component | CPU p50 / p95 | CPU request | Memory p50 / p95 | Memory request | Storage |
|---|---|---|---|---|---|
| OpenShift Virtualization | 0.13 / 0.30 | 1.36 | 9.6 / 10.0 | 6.4 | – |
| OpenShift Data Foundation | 5.44 / 8.30 | 20.9 | 47.4 / 55.6 | 63.0 | Raw disks for Ceph, sized to your workload |
| Local Storage Operator | 0.14 / 0.36 | 0.13 | 0.7 / 0.7 | 0.5 | – |
| NMState | 0.22 / 0.37 | 0.45 | 0.4 / 0.5 | 0.5 | – |

## Comparing with the Capacity section

[Capacity](scobasic.md#capacity) gives about 15 CPU and 39 GB of requests for the SCO platform, measured on a dedicated three-node cluster. This page's request total is about 18 CPU and 38 GiB. The two were measured on different clusters, with different versions and loads. For planning, take the higher figure for each, and size memory from the measured usage above.
