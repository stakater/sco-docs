# How to Add a Node Pool to an OpenShift Cluster

Learn how to add a pool of worker nodes of another size to an OpenShift cluster with an OpenShiftNodePool claim, and how to scale and remove it.

Sam, a senior platform engineer at ACME Corp, runs a cluster with three `medium` nodes for a product team. The team now needs two larger nodes for a memory-hungry service. Sam adds a second node pool to the same cluster instead of provisioning another cluster.

## Prerequisites

- An [OpenShift cluster](provision-openshift-cluster.md) in the same project. The cluster can still be starting: the node pool waits for it
- The `openshiftnodepool.kubernetes.cloud.stakater.com` API available
- `kubectl` configured with your organisation project kubeconfig
- Sufficient permissions to create `OpenShiftNodePool` resources

## What Gets Created

When you create an OpenShiftNodePool claim, the platform provisions:

- A **node pool** on the cluster, with the number of nodes and the node size that you ask for
- Nodes that run the **same OpenShift release** as the cluster
- The **node labels** that you list, on every node of the node pool (optional)

A cluster already has a default node pool, set in the `defaultNodepool` section of its OpenShiftCluster claim. Node pools that you add do not change it.

## Step 1: Choose a Name, a Size and a Number of Nodes

**The name** is the claim's `metadata.name`. It must differ from the name of the cluster, because the default node pool of the cluster already uses that name. A name such as `<cluster>-workers` is safe.

**The size** is one of `medium`, `large`, `large-compact` and `xlarge`. Every node of the node pool has this size. See [Node Sizes](../../api-reference/public-apis/openshift-node-pool.md#node-sizes) for the CPU, memory and disk of each size.

**The number of nodes** is between 1 and 100.

`size` and `replicas` have no default. The claim always says how many nodes of which size the node pool has.

## Step 2: Create the Claim

Create a file named `node-pool.yaml`. `clusterRef.name` is the name of the OpenShiftCluster claim in the same project:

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

### Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `parameters.clusterRef.name` | Yes | - | Name of the OpenShiftCluster claim that the node pool belongs to. The cluster must be in the same project. |
| `parameters.size` | Yes | - | Node size: `medium`, `large`, `large-compact` or `xlarge` |
| `parameters.replicas` | Yes | - | Number of nodes in the node pool (1–100) |
| `parameters.labels` | No | - | Labels for the nodes of this node pool, for example `role: worker` |

## Step 3: Apply the Claim

```bash
kubectl apply -f node-pool.yaml
```

## Step 4: Verify

List the node pool:

```bash
kubectl get openshiftnodepool my-cluster-workers
```

Typical output when the node pool is ready:

```text
NAME                 CLUSTER      VERIFIED   PHASE   PROGRESS
my-cluster-workers   my-cluster   true       Ready   2/2
```

| Column | Meaning |
|--------|---------|
| `CLUSTER` | The cluster that the claim names |
| `VERIFIED` | `true` when the platform has found that cluster in the project |
| `PHASE` | `WaitingForCluster` until the cluster is found and its control plane is available. Then `Creating` while no node is ready, `Scaling` while some nodes are ready, and `Ready` |
| `PROGRESS` | Ready nodes out of wanted nodes |

`status.message` explains the phase in words:

```bash
kubectl get openshiftnodepool my-cluster-workers -o jsonpath="{.status.message}"
```

In the console, open the cluster. Its detail page lists the node pools of the cluster on the **Node Pools** tab.

On the cluster itself, the new nodes carry the labels of the claim. With the `customer-admin` role on the cluster you can list them, here for a node pool with the label `role: worker`:

```bash
oc get nodes -l role=worker
```

## Scale a Node Pool

Change `replicas` in `node-pool.yaml`, for example from `2` to `3`, and apply the file again:

```bash
kubectl apply -f node-pool.yaml
```

While nodes are added, the phase is `Scaling` and `PROGRESS` counts the ready nodes, for example `2/3`. The node pool is done when the phase is `Ready` again and `PROGRESS` shows the new number.

## Run a Cluster without the Default Node Pool

To choose every node pool of a cluster yourself, create the cluster with `defaultNodepool.enabled: false`, and then add node pools as described above:

```yaml
apiVersion: kubernetes.cloud.stakater.com/v1
kind: OpenShiftCluster
metadata:
  name: my-cluster
spec:
  parameters:
    defaultNodepool:
      enabled: false
      size: medium
      replicas: 3
    networking:
      mode: public
```

- `size` and `replicas` are still required in the `defaultNodepool` section. With `enabled: false` the platform creates no nodes from them.
- Such a cluster has no worker nodes until its first node pool is ready.

## Remove a Node Pool

Delete the claim. The platform removes the node pool and its nodes:

```bash
kubectl delete openshiftnodepool my-cluster-workers
```

Before you delete a node pool, make sure that the other nodes of the cluster have room for its workloads.

!!! warning
    Deleting an OpenShiftCluster claim does not delete the OpenShiftNodePool claims that refer to it. Delete the node pools of a cluster before you delete the cluster.

## If the Node Pool Does Not Become Ready

| What you see | Why | What to do |
|--------------|-----|------------|
| The API rejects the claim because `size` or `replicas` is missing or not allowed | Both are required. `size` must be `medium`, `large`, `large-compact` or `xlarge`, and `replicas` 1 to 100 | Set both fields |
| Phase `WaitingForCluster`, `VERIFIED` is `false`, and `status.message` is `Waiting to resolve OpenShiftCluster '<name>'` | The platform has not found a cluster with that name in the project. A wrong name is not reported as an error: the node pool keeps waiting | Compare `clusterRef.name` with the output of `kubectl get openshiftcluster`. Create the node pool in the project of the cluster |
| Phase `WaitingForCluster`, `VERIFIED` is `true`, and `status.message` is `Waiting for the control plane of OpenShiftCluster '<name>' to become Available` | The cluster exists and is still starting | Wait. Follow the cluster as described in [Provision an OpenShift Cluster](provision-openshift-cluster.md) |
| The node pool is never created, and the conditions of the claim report a general error | The claim has the same name as the cluster, which is the name of the default node pool | Delete the claim and create it again under another name |

## Full Example

A node pool of two `large-compact` nodes with two node labels:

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

## What's Next?

- [Provision an OpenShift Cluster](provision-openshift-cluster.md) - Create the cluster and set its default node pool
- [Connect to an OpenShift Cluster](connect-to-openshift-cluster.md) - Join the mesh, open the console and sign in
- [OpenShift Node Pool API](../../api-reference/public-apis/openshift-node-pool.md) - Every field, status value and phase
