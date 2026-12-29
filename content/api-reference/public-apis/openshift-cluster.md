# OpenShift Cluster

Provisions a managed OpenShift hosted cluster with a T-shirt sized default node pool, single sign-on integration, and group-based access control.

## API Details

| Field | Value |
|-------|-------|
| **API Group** | `kubernetes.cloud.stakater.com` |
| **Version** | `v1` |
| **Kind** | `OpenShiftCluster` |
| **Scope** | Namespace-scoped |

The claim name (`metadata.name`) is the name of the cluster. It becomes part of the cluster's addresses, so it can have at most 63 characters.

This page describes the API as of platform release 1.3.0 (see the [Release Notes](../../release-notes/index.md)). Earlier releases lack some of the fields and status values below.

## Spec Parameters

All parameters are nested under `spec.parameters`. Every parameter is optional. `spec.parameters` itself must be present, and it can be empty (`parameters: {}`).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `version` | `string` | `4.19` | OpenShift version. See [Versions](#versions). |
| `defaultNodepool` | `object` | `enabled: true`, `size: medium`, `replicas: 3` | The node pool that is created with the cluster. When you set this section, `size` and `replicas` are required. |
| `defaultNodepool.enabled` | `boolean` | `true` | Create the default node pool. Set to `false` to add the node pools yourself with `OpenShiftNodePool` claims. |
| `defaultNodepool.size` | `string` | none (`medium` when the section is left out) | Node size. Allowed: `medium`, `large`, `large-compact`, `xlarge`. See [Node Sizes](#node-sizes). |
| `defaultNodepool.replicas` | `integer` | none (`3` when the section is left out) | Number of nodes in the default node pool (1–10) |
| `defaultNodepool.labels` | `object` | - | Node labels, as key and value pairs, for every node of the default node pool. The platform puts them on again whenever a node is replaced. |
| `networking.mode` | `string` | `public` | Network access mode for the cluster API and console. Allowed: `public`, `private` |
| `networking.publicIngresses` | `array` | - | Public entry points for applications on a private cluster, at most 5 (see below). Only allowed when `mode` is `private`. |
| `access.groups` | `array` | - | Grants organisation groups a role on the cluster (see below) |
| `clusterName` | `string` | the claim name | Name of the cluster (1–63 characters). Kept so that older claims that set it keep working. Leave it out of new claims. |

### Versions

| Value | Meaning |
|-------|---------|
| `4.18`, `4.19`, `4.20`, `4.21`, `4.22` | One release of that OpenShift version, chosen by the platform |
| `4.18.28`, `4.20.34`, `4.20.42` | Exactly that release |

- Write the value in quotes, for example `version: "4.20"`. Without quotes, YAML reads `4.20` as the number `4.2`, and the API refuses it.
- A platform can offer fewer versions than the API accepts. A version that the platform does not offer is refused after you apply the claim, with the phase `VersionUnsupported` (see [Phases](#phases)).
- To upgrade a cluster, change this field. See [Upgrades](#upgrades).

### Node Sizes

| Size | CPU | Memory | Disk |
|------|-----|--------|------|
| `medium` | 4 vCPU | 16 GiB | 200 GiB |
| `large` | 8 vCPU | 32 GiB | 500 GiB |
| `large-compact` | 8 vCPU | 32 GiB | 300 GiB |
| `xlarge` | 16 vCPU | 64 GiB | 1 TiB |

The values are per node and are the defaults of the platform. Your platform provider can change them, so ask your platform administrator when the exact size matters.

### `networking.publicIngresses[]`

Each entry adds a router to a private cluster. The router has its own public IP address and serves one domain, for the routes in the namespaces that you select. Everything else on the cluster stays private.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | `string` | required | Name of the public ingress, unique within the cluster. 1–15 lower-case letters, digits or `-`, starting with a letter and ending with a letter or a digit. `default` is reserved. |
| `domain` | `string` | required | Domain that the public ingress serves, for example `public.example.com`, unique within the cluster. Lower case, at most 253 characters. Routes use hostnames under this domain. |
| `namespaceSelector` | `object` | `stakater.com/public-ingress: <name>` | Namespace labels, as key and value pairs. The public ingress serves the routes of the namespaces on the cluster that carry these labels. |
| `ip` | `string` | assigned by the platform | Public IPv4 address to keep for this ingress. Set it so that the address, and the DNS record that points at it, stay the same when the platform recreates the load balancer of the ingress. When empty, the platform assigns an address, which can change when the load balancer is recreated. |

The API refuses a claim that breaks one of these rules, with the message shown:

| Rule | Message |
|------|---------|
| Public ingresses need a private cluster | `publicIngresses is only allowed when mode is private` |
| The name `default` is taken | `name 'default' is reserved for the cluster's private router` |
| Names are unique | `publicIngresses[].name must be unique` |
| Domains are unique | `publicIngresses[].domain must be unique` |

### `access.groups[]`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `name` | `string` | 1–253 characters, RFC 1123 subdomain | Organisation group name, exactly as it appears in your single sign-on. Names reserved for platform access are rejected: `customer-admin`, and names starting with `stakater-` or ending in `-cluster-admin` or `-stakater-admin`. |
| `role` | `string` | `view`, `edit`, `admin`, or `customer-admin` | Access level to grant the group. See [Access Roles](#access-roles). |

#### Access Roles

Every role applies to all projects on the cluster except the platform-managed ones (such as `default`, `kube-*` and `openshift-*`).

| Role | Grants |
|------|--------|
| `view` | read-only access to resources |
| `edit` | create and modify resources |
| `admin` | full administration, including managing access within each project |
| `customer-admin` | everything `admin` grants, plus selected cluster-wide permissions: browsing the full operator catalog, viewing nodes and storage classes, and managing cluster resource quotas. Nodes are read-only and privileged workloads are not allowed. |

`cluster-admin` and any role not listed above are rejected.

By default `customer-admin` is restricted as described in the table. It can browse the operator catalog but cannot create the operator group that an installation needs, so installing operators requires full cluster administration. Your platform administrator can enable full cluster administration for your organisation or for a single cluster. Members of a `customer-admin` group then also become cluster administrators, including in the platform-managed namespaces. The claim cannot change this setting.

## Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `status.phase` | `string` | Current phase. See [Phases](#phases). |
| `status.message` | `string` | Explains the current state in words. When a version is refused, it says why. |
| `status.version` | `string` | OpenShift version that the cluster runs. During an upgrade it stays on the previous version until the control plane has finished the new one. |
| `status.upgrade` | `object` | The upgrade that is running. Absent when no upgrade is running. |
| `status.upgrade.targetVersion` | `string` | Version that the cluster is being upgraded to |
| `status.upgrade.stage` | `string` | `ControlPlane`, then `ClusterOperators`, then `WorkerNodes`. See [Upgrades](#upgrades). |
| `status.upgrade.percent` | `integer` | Progress of the cluster operators, 0–100. Set only in the `ClusterOperators` stage, when OpenShift reports a percentage. |
| `status.upgrade.progress` | `string` | Short summary of the target version and the current step, for example `→ 4.22.13 · 56%` |
| `status.upgrade.startedAt` | `string` | When the current stage started. Set in the `ControlPlane` and `ClusterOperators` stages. |
| `status.consoleUrl` | `string` | URL to access the OpenShift console |
| `status.apiEndpoint` | `string` | Kubernetes API server endpoint URL |
| `status.publicIngresses[]` | `array` | One entry for each public ingress, with its `name`, its `domain` and the `ip` that the wildcard DNS record of the domain must point to. An entry appears when its router runs. `ip` is empty until an address is assigned. |
| `status.credentials.username`, `status.credentials.password` | `string` | Bootstrap credentials for console access. Present only where the platform provisions clusters without single sign-on. |
| `status.conditions` | `array` | Standard Kubernetes conditions |

### Phases

| Phase | Console badge | Meaning |
|-------|---------------|---------|
| `Unknown` | unknown | The platform has not reported on the cluster yet. A new cluster starts here. |
| `Creating` | progressing | The cluster is being created |
| `Reconciling` | progressing | The platform is applying the configuration of the cluster |
| `WaitingForCertificate` | progressing | The TLS certificate of the cluster does not exist yet. `status.message` names it. The cluster continues when the certificate exists. |
| `APIServerReady` | progressing | The API server of the cluster is starting |
| `OperatorsProgressing` | progressing | The API server runs and the cluster operators are starting |
| `Available` | ready | The control plane is available and the cluster operators are healthy |
| `Upgrading` | progressing | An upgrade is running. It lasts from the version change until every node of the default node pool runs the new version. |
| `Degraded` | error | The cluster reports a problem |
| `ConfigInvalid` | error | The platform rejected the configuration of the cluster. `status.message` gives the reason. |
| `ReleaseImageInvalid` | error | The platform rejected the OpenShift release of the requested version. Nothing progresses until you change `version`. |
| `VersionUnsupported` | error | The platform does not offer the requested version. A new cluster is not created. An existing cluster stays on its version until you change `version`. |

`Available` and `Degraded` are reported only after the first installation of the cluster has completed. Until then the cluster shows one of the progress phases, and `status.message` says what it waits for.

## Upgrades

- To upgrade a cluster, change `version` to a later value. The how-to guide has the steps: [Upgrade a Cluster](../../how-to-guides/user/provision-openshift-cluster.md#upgrade-a-cluster).
- The platform does not check that the change is an upgrade path that Red Hat supports. It gives the new release to the cluster as it is. Check the path yourself before you change the field.
- While the upgrade runs, the phase is `Upgrading` and `status.upgrade` shows the stage:

| `status.upgrade.stage` | What happens | `status.upgrade.progress` |
|------------------------|--------------|---------------------------|
| `ControlPlane` | The control plane moves to the new release | `→ 4.22.13 · control plane` |
| `ClusterOperators` | The cluster operators update | `→ 4.22.13 · 56%`, or `→ 4.22.13 · cluster operators` when OpenShift reports no percentage |
| `WorkerNodes` | The nodes of the default node pool are replaced by nodes on the new release | `→ 4.22.13 · worker nodes` |

- `status.version` shows the previous version in the first two stages and the new version in the `WorkerNodes` stage.
- Node pools that you added with `OpenShiftNodePool` claims take the release of their cluster. `status.upgrade` follows the default node pool only.
- An upgrade also starts without a change to the claim when your platform provider changes the release that a version value stands for.
- A version that is refused does not change a running cluster: the cluster keeps the version it runs. For `VersionUnsupported`, `status.message` ends with `Still running <version>.`

## Examples

### Minimal

Every value in this claim is also the default:

```yaml
apiVersion: kubernetes.cloud.stakater.com/v1
kind: OpenShiftCluster
metadata:
  name: my-cluster
spec:
  parameters:
    defaultNodepool:
      enabled: true
      size: medium
      replicas: 3
    networking:
      mode: public
```

### With Access Groups

```yaml
apiVersion: kubernetes.cloud.stakater.com/v1
kind: OpenShiftCluster
metadata:
  name: prod-cluster
spec:
  parameters:
    defaultNodepool:
      enabled: true
      size: medium
      replicas: 3
    networking:
      mode: public
    version: "4.19"
    access:
      groups:
        - name: platform-admins
          role: admin
        - name: auditors
          role: view
        - name: platform-operators
          role: customer-admin
```

### Private Cluster with Public Ingresses

```yaml
apiVersion: kubernetes.cloud.stakater.com/v1
kind: OpenShiftCluster
metadata:
  name: prod-cluster
spec:
  parameters:
    defaultNodepool:
      enabled: true
      size: medium
      replicas: 3
    networking:
      mode: private
      publicIngresses:
        - name: public
          domain: public.example.com
          ip: 203.0.113.10
          namespaceSelector:
            router: public
        - name: partner
          domain: partner.example.com
    version: "4.22"
```

## How-to Guide

[Provision an OpenShift Cluster](../../how-to-guides/user/provision-openshift-cluster.md)

## Related

- [OpenShift Node Pool](./openshift-node-pool.md) — adds node pools to a cluster, next to or instead of its default node pool.
