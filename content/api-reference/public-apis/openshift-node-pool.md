# OpenShift Node Pool

Adds a pool of worker nodes of one size to an existing OpenShift cluster. Use it to give a cluster nodes of more than one size, or to run a cluster without its default node pool.

## API Details

| Field | Value |
|-------|-------|
| **API Group** | `kubernetes.cloud.stakater.com` |
| **Version** | `v1` |
| **Kind** | `OpenShiftNodePool` |
| **Scope** | Namespace-scoped |

The claim name (`metadata.name`) is the name of the node pool. It must differ from the name of the cluster: the default node pool of the cluster already uses that name.

This page describes the API as of platform release 1.3.0 (see the [Release Notes](../../release-notes/index.md)). Earlier releases differ: they accept the size `small`, and some of them give `size` and `replicas` a default instead of requiring them.

## Spec Parameters

All parameters are nested under `spec.parameters`.

### Required

| Field | Type | Description |
|-------|------|-------------|
| `clusterRef.name` | `string` | Name of the `OpenShiftCluster` claim that the node pool belongs to (1–63 characters). The cluster must be in the same project. |
| `size` | `string` | Node size. Allowed: `medium`, `large`, `large-compact`, `xlarge`. See [Node Sizes](#node-sizes). |
| `replicas` | `integer` | Number of nodes in the node pool (1–100) |

`size` and `replicas` have no default, so the claim always says how many nodes of which size the node pool has.

### Optional

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `labels` | `object` | - | Labels, as key and value pairs, for the nodes of this node pool, for example `role: worker` |

### Node Sizes

| Size | CPU | Memory | Disk |
|------|-----|--------|------|
| `medium` | 4 vCPU | 16 GiB | 200 GiB |
| `large` | 8 vCPU | 32 GiB | 500 GiB |
| `large-compact` | 8 vCPU | 32 GiB | 300 GiB |
| `xlarge` | 16 vCPU | 64 GiB | 1 TiB |

The values are per node and are the defaults of the platform. They are the same as for the default node pool of a cluster. Your platform provider can change them, so ask your platform administrator when the exact size matters.

## Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `status.ready` | `boolean` | Whether the node pool is ready |
| `status.phase` | `string` | Current phase. See [Phases](#phases). |
| `status.desiredReplicas` | `integer` | Number of nodes that the node pool should have |
| `status.readyReplicas` | `integer` | Number of nodes that are ready now |
| `status.progress` | `string` | Ready nodes out of wanted nodes, for example `3/3` |
| `status.message` | `string` | Explains the current state in words |
| `status.clusterRef.name` | `string` | Name of the cluster, as in `clusterRef.name` |
| `status.clusterRef.kind` | `string` | Always `OpenShiftCluster` |
| `status.clusterRef.apiVersion` | `string` | Always `kubernetes.cloud.stakater.com/v1` |
| `status.clusterRef.available` | `boolean` | `true` when the platform has found the cluster that `clusterRef.name` names |
| `status.clusterRef.uid` | `string` | Identifier that the platform has for the cluster. Present when the cluster is found. |
| `status.clusterRef.message` | `string` | Says that the node pool waits for the cluster. Present while the cluster is not found. |
| `status.conditions` | `array` | Standard Kubernetes conditions |

`kubectl get openshiftnodepool` shows four of these values as columns: `CLUSTER` (`clusterRef.name`), `VERIFIED` (`status.clusterRef.available`), `PHASE` and `PROGRESS`.

### Phases

| Phase | Console badge | Meaning |
|-------|---------------|---------|
| `WaitingForCluster` | progressing | The node pool waits for its cluster. Either the platform has not found an `OpenShiftCluster` with that name in the project, or the control plane of the cluster is not available yet. `status.message` says which. |
| `Creating` | progressing | The node pool is created and no node is ready yet |
| `Scaling` | progressing | Some nodes are ready, and fewer than the node pool should have |
| `Updating` | progressing | A configuration change is being rolled out to the nodes |
| `Pending` | progressing | None of the other phases applies, for example while the node pool has more nodes than it should have |
| `Ready` | ready | The node pool is ready and has the number of nodes it should have |

While the node pool waits, `status.message` is one of:

| `status.message` | Meaning |
|------------------|---------|
| `Waiting to resolve OpenShiftCluster '<name>'` | The platform has not found a cluster with that name in the project. A wrong name is not reported as an error: the node pool keeps waiting. |
| `Waiting for the control plane of OpenShiftCluster '<name>' to become Available` | The cluster exists, and its control plane is not available yet |

## Behaviour

- The platform creates the node pool when it has found the cluster and the control plane of the cluster is available. Until then the phase is `WaitingForCluster`.
- A node pool that exists is kept. The platform does not remove it while its cluster is not available, for example during an upgrade.
- The nodes run the OpenShift release of their cluster. When the cluster is upgraded, the node pool takes the new release and its nodes are replaced.
- A node pool with the same name as its cluster is not created, because the default node pool of the cluster uses that name. The conditions of the claim then report a general error.
- To scale a node pool, change `replicas`.
- Deleting an `OpenShiftCluster` claim does not delete the `OpenShiftNodePool` claims that refer to it. Delete the node pools first.

## Examples

### Minimal

```yaml
apiVersion: kubernetes.cloud.stakater.com/v1
kind: OpenShiftNodePool
metadata:
  name: my-cluster-workers
spec:
  parameters:
    clusterRef:
      name: my-cluster
    size: large
    replicas: 2
```

### With Node Labels

```yaml
apiVersion: kubernetes.cloud.stakater.com/v1
kind: OpenShiftNodePool
metadata:
  name: my-cluster-workers
spec:
  parameters:
    clusterRef:
      name: my-cluster
    size: large-compact
    replicas: 2
    labels:
      role: worker
      tier: app
```

## How-to Guide

[Add a Node Pool to an OpenShift Cluster](../../how-to-guides/user/add-openshift-node-pool.md)

## Related

- [OpenShift Cluster](./openshift-cluster.md) — the cluster that a node pool belongs to. Its `defaultNodepool` section sets the default node pool.
