# How to Provision an OpenShift Cluster

Learn how to provision a managed OpenShift cluster for your team with an OpenShiftCluster claim, and how to upgrade it later.

Sam, a senior platform engineer at ACME Corp, needs to provide a dedicated OpenShift cluster for a product team. Sam can provision a fully managed cluster with a default node pool, networking mode, and group-based access — all through a single claim.

## Prerequisites

- Access to your organisation's project
- The `openshiftcluster.kubernetes.cloud.stakater.com` API available
- `kubectl` configured with your organisation project kubeconfig
- Sufficient permissions to create `OpenShiftCluster` resources

## What Gets Created

When you create an OpenShiftCluster claim, the platform provisions:

- A managed **OpenShift hosted cluster** with a dedicated control plane
- A default **node pool** of the size you choose (`medium`, `large`, `large-compact` or `xlarge`)
- **Single sign-on integration** so users can sign in with their organisation identity
- **Group-to-role bindings** for cluster access (optional)
- The **console URL** and the **API endpoint** of the cluster, exposed on the claim status

## In the Console

Clusters are under **Containers** in the sidebar:

![The OpenShift cluster list in the console]({{ screenshot: cluster-list }})

The create form opens in **Standard** mode. It asks for the project and the cluster name, and shows the version and the default node pool with the platform defaults filled in:

![The Create OpenShift Cluster form in Standard mode]({{ screenshot: cluster-create-standard }})

**Advanced** reveals the rest of the claim further down the form: the networking **Mode** as a Public / Private choice with what each one exposes, the **Public Ingresses** of a private cluster, and the **Access** groups:

![The lower part of the create form in Advanced mode, showing the networking mode choice, the public ingresses and the access groups]({{ screenshot: cluster-create-advanced }})

## Step 1: Minimal Configuration

Create a file named `cluster.yaml`. The name of the claim is the name of the cluster:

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

No parameter is required. The example writes out the default node pool and the networking mode, and both are also the defaults: a `medium` node pool with `3` nodes and `public` networking. It leaves out the version, which defaults to `4.19`.

### The Cluster Name

The claim name (`metadata.name`) is the name of the cluster. It becomes part of the cluster's addresses, so use at most 63 characters.

`parameters.clusterName` is optional and defaults to the claim name. It is kept so that older claims that set it keep working. Leave it out of new claims.

## Step 2: Full Configuration

For production use, customise the version, node pool size, networking mode, and access groups:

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

### Optional Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `parameters.version` | `4.19` | OpenShift version: `4.18`, `4.19`, `4.20`, `4.21` or `4.22`, or one of the exact releases `4.18.28`, `4.20.34` and `4.20.42`. See [Choosing a Version](#choosing-a-version). |
| `parameters.defaultNodepool.enabled` | `true` | Create a default node pool with the cluster. Set to `false` to manage node pools separately with `OpenShiftNodePool` claims. |
| `parameters.defaultNodepool.size` | `medium` | Node size of the default node pool: `medium`, `large`, `large-compact` or `xlarge`. Each size is a fixed amount of CPU, memory and disk per node: see [Node Sizes](../../api-reference/public-apis/openshift-cluster.md#node-sizes). |
| `parameters.defaultNodepool.replicas` | `3` | Number of nodes in the default node pool (1–10) |
| `parameters.defaultNodepool.labels` | - | Node labels for every node of the default node pool. The platform puts them on again whenever a node is replaced. |
| `parameters.networking.mode` | `public` | Network access mode for the cluster API and console: `public` or `private`. **Choose this at creation** — see [Changing the networking mode later](#changing-the-networking-mode-later). |
| `parameters.networking.publicIngresses` | - | Public entry points for applications on a private cluster. See [Publish an Application from a Private Cluster](#publish-an-application-from-a-private-cluster). |
| `parameters.access.groups` | - | Grants organisation groups a role on the cluster (see below) |

The defaults of `size` and `replicas` apply when you leave out the whole `defaultNodepool` section. When you write the section, set both, also with `enabled: false`.

### Choosing a Version

- A value such as `4.20` stands for one release of OpenShift 4.20, which the platform has chosen. A value such as `4.20.42` is exactly that release.
- Write the value in quotes: `version: "4.20"`. Without quotes, YAML reads `4.20` as the number `4.2`, and the API refuses it.
- Your platform can offer fewer versions than the API accepts. Ask your platform administrator which versions your platform offers. When you ask for a version that it does not offer, the claim is refused: see [If the Claim Is Refused](#if-the-claim-is-refused).

### Changing the Networking Mode Later

`networking.mode` is chosen when the cluster is created. Changing it on an **existing** cluster is a scheduled migration carried out by Stakater, not a self-service edit — **contact support to arrange one** rather than changing the field yourself.

Editing it on a running cluster starts a conversion that cannot complete on its own. Every node in the cluster is replaced, and several steps in between need platform-level access that is not available from your project:

- Console and API sign-in stop working immediately, before anything else has moved.
- Public DNS keeps pointing at the old addresses until the records are rebuilt by hand.
- The first node replacement stalls indefinitely and has to be cleared manually.
- Workloads using shared (NFS) storage lose their mounts silently and need restarting afterward.
- Any LoadBalancer service you expose on a public address can go dark for the length of the node replacement.

A migration arranged with support covers all of that in one agreed window, including what you need to do on your side and roughly how long each part takes.

Creating a new cluster in the mode you want, and moving workloads across, is often quicker and less disruptive than converting one — worth discussing when you get in touch.

### Access Grants

Each entry under `access.groups` grants an organisation group a role on the cluster. Every role applies to all projects on the cluster except the platform-managed ones (such as `default`, `kube-*` and `openshift-*`).

| Field | Description |
|-------|-------------|
| `name` | Organisation group name, exactly as it appears in your single sign-on. Must be a valid Kubernetes name (RFC 1123 subdomain). Names reserved for platform access are rejected: `customer-admin`, and names starting with `stakater-` or ending in `-cluster-admin` or `-stakater-admin`. |
| `role` | Access level to grant: `view`, `edit`, `admin`, or `customer-admin`. |

**What each role grants:**

| Role | Grants |
|------|--------|
| `view` | read-only access to resources |
| `edit` | create and modify resources |
| `admin` | full administration, including managing access within each project |
| `customer-admin` | everything `admin` grants, plus selected cluster-wide permissions: browsing the full operator catalog, viewing nodes and storage classes, and managing cluster resource quotas. Nodes are read-only and privileged workloads are not allowed. |

`cluster-admin` and any role not listed above are rejected.

Group membership is read when a member signs in to the cluster. Someone added to the group after their last sign-in must sign out and back in before the grant applies to them.

!!! note "Full cluster administration"
    By default `customer-admin` is restricted as described in the table. It can browse the operator catalog but cannot create the operator group that an installation needs, so installing operators requires full cluster administration. Your platform administrator can enable full cluster administration for your organisation or for a single cluster. Members of a `customer-admin` group then also become cluster administrators, including in the platform-managed namespaces. The claim cannot change this setting.

## Step 3: Apply the Claim

```bash
kubectl apply -f cluster.yaml
```

## Step 4: Monitor Provisioning

Cluster provisioning takes several minutes. Monitor progress:

```bash
kubectl get openshiftcluster my-cluster
```

Check the detailed status and conditions:

```bash
kubectl describe openshiftcluster my-cluster
```

Once provisioning completes, the claim reports `READY=True` and `SYNCED=True`:

```text
NAME         READY   SYNCED   AGE
my-cluster   True    True     15m
```

For a more granular view, read `status.phase` and `status.message` directly:

```bash
kubectl get openshiftcluster my-cluster -o jsonpath="{.status.phase}"
kubectl get openshiftcluster my-cluster -o jsonpath="{.status.message}"
```

A new cluster shows `Unknown` until the platform first reports on it. It then shows progress phases such as `Reconciling`, `APIServerReady` and `OperatorsProgressing`, and it ends at `Available`. The [API reference](../../api-reference/public-apis/openshift-cluster.md#phases) explains every phase.

The cluster's detail page in the console shows the same phase, alongside the console URL and API endpoint that [Step 5](#step-5-access-the-cluster) reads out of the status:

![A cluster detail page showing the phase and access grants]({{ screenshot: cluster-detail }})

The console URL and API endpoint are in the **Status** block further down the page, shown in **Advanced** mode.

## Step 5: Access the Cluster

Once the cluster is ready, the claim status exposes the console URL and the API endpoint:

```bash
kubectl get openshiftcluster my-cluster -o jsonpath="{.status.consoleUrl}"
kubectl get openshiftcluster my-cluster -o jsonpath="{.status.apiEndpoint}"
```

Users sign in through your organisation's identity provider with the roles granted via `access.groups`. A private cluster is reachable only over your organisation's mesh. [Connect to an OpenShift Cluster](connect-to-openshift-cluster.md) walks through enrolling a device, opening the console and logging in with the CLI.

## Upgrade a Cluster

To upgrade a cluster, change `version` on its claim to a later value. The platform then upgrades the control plane first and the nodes of the default node pool last.

!!! warning
    The platform does not check that the change is an upgrade path that Red Hat supports. It gives the new release to the cluster as it is. Before you change the field, check with Red Hat's documentation that an update from the version your cluster runs to the new release is supported. Ask your platform administrator which release a value such as `4.22` stands for on your platform.

1. Read the version that the cluster runs:

    ```bash
    kubectl get openshiftcluster my-cluster -o jsonpath="{.status.version}"
    ```

1. Change `version` in `cluster.yaml`, for example from `"4.21"` to `"4.22"`, and apply the file again:

    ```bash
    kubectl apply -f cluster.yaml
    ```

1. Follow the upgrade on the claim status:

    ```bash
    kubectl get openshiftcluster my-cluster -o jsonpath="{.status.phase}"
    kubectl get openshiftcluster my-cluster -o jsonpath="{.status.upgrade}"
    ```

    While the upgrade runs, the phase is `Upgrading` and `status.upgrade` looks like this:

    ```json
    {"percent":56,"progress":"→ 4.22.13 · 56%","stage":"ClusterOperators","startedAt":"2026-10-14T10:00:00Z","targetVersion":"4.22.13"}
    ```

The upgrade has three stages:

| `status.upgrade.stage` | What happens | `status.upgrade.progress` |
|------------------------|--------------|---------------------------|
| `ControlPlane` | The control plane moves to the new release | `→ 4.22.13 · control plane` |
| `ClusterOperators` | The cluster operators update. `status.upgrade.percent` shows how far they are, when OpenShift reports it | `→ 4.22.13 · 56%` |
| `WorkerNodes` | The nodes of the default node pool are replaced by nodes on the new release | `→ 4.22.13 · worker nodes` |

What to expect:

- `status.version` stays on the previous version until the control plane has finished the new one. It shows the new version in the `WorkerNodes` stage.
- The phase stays `Upgrading` until every node of the default node pool runs the new release. Then `status.upgrade` disappears.
- In the console, the cluster's detail page shows the same progress under **Upgrade**.
- Node pools that you added with `OpenShiftNodePool` claims take the new release of their cluster too. `status.upgrade` follows the default node pool only.

When the new version is refused, the cluster keeps running its version. See [If the Claim Is Refused](#if-the-claim-is-refused).

## Publish an Application from a Private Cluster

A private cluster has no public address. To publish some of its applications to the internet, add a public ingress to the claim. A public ingress is an extra router with its own public IP address. It serves one domain, for the routes in the namespaces that you select. Everything else on the cluster stays private.

- Public ingresses are only allowed with `networking.mode: private`, and a cluster can have at most 5.
- A public ingress carries HTTP and HTTPS (ports 80 and 443) only.
- The platform does not issue a certificate for the domain. Each route brings its own certificate.

1. Add `networking.publicIngresses` to the claim and apply it:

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

    The first entry asks for a fixed public address and selects namespaces with the label `router: public`. The second entry takes the defaults: the platform assigns an address, and the ingress selects namespaces with the label `stakater.com/public-ingress: partner`.

1. Read the address of each public ingress from the claim status. An entry appears when its router runs, and its `ip` is empty until an address is assigned:

    ```bash
    kubectl get openshiftcluster prod-cluster -o jsonpath="{.status.publicIngresses}"
    ```

    ```json
    [{"domain":"partner.example.com","ip":"203.0.113.27","name":"partner"},{"domain":"public.example.com","ip":"203.0.113.10","name":"public"}]
    ```

1. At your DNS provider, create a wildcard record for each domain that points to its address, for example `*.partner.example.com` to `203.0.113.27`.

1. On the cluster, label each namespace whose routes you want to publish with the labels of the public ingress:

    ```bash
    oc label namespace shop stakater.com/public-ingress=partner
    ```

1. In that namespace, create a route with a hostname under the domain, for example `shop.partner.example.com`, and give the route its own TLS certificate.

1. From a machine outside your organisation's mesh, check that the application answers:

    ```bash
    curl -I https://shop.partner.example.com
    ```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `publicIngresses[].name` | required | Name of the public ingress, unique within the cluster. 1–15 lower-case letters, digits or `-`, starting with a letter. `default` is reserved. |
| `publicIngresses[].domain` | required | Domain that the public ingress serves, unique within the cluster. Routes use hostnames under this domain. |
| `publicIngresses[].namespaceSelector` | `stakater.com/public-ingress: <name>` | Namespace labels that select the namespaces whose routes the public ingress serves |
| `publicIngresses[].ip` | assigned by the platform | Public IPv4 address to keep for this ingress, so that the address and its DNS record stay the same when the platform recreates the load balancer of the ingress. Without it, the assigned address can change. |

If `ip` stays empty in the status, the platform has not assigned a public address. Ask your platform administrator.

## If the Claim Is Refused

| What you see | Why | What to do |
|--------------|-----|------------|
| The API rejects the claim because `version` is not an allowed value, or is not a string | The value is not in the list of versions, or it is written without quotes | Use a value from [Choosing a Version](#choosing-a-version), in quotes |
| The API rejects the claim because `defaultNodepool.size` or `defaultNodepool.replicas` is missing or not allowed | The `defaultNodepool` section needs both. `size` must be `medium`, `large`, `large-compact` or `xlarge`, and `replicas` 1 to 10 | Set both fields |
| The API rejects the claim with `publicIngresses is only allowed when mode is private` | Public ingresses need a private cluster | Remove `publicIngresses`, or create the cluster with `mode: private` |
| The API rejects the claim with `name 'default' is reserved for the cluster's private router`, `publicIngresses[].name must be unique` or `publicIngresses[].domain must be unique` | Two public ingresses share a name or a domain, or one is named `default` | Give each public ingress its own name and domain |
| The phase is `VersionUnsupported` and `status.message` starts with `OpenShift <version> is not supported` | The platform does not offer this version. The message lists the versions that it supports. A new cluster is not created. An existing cluster keeps its version, and the message ends with `Still running <version>.` | Change `version` to one of the listed versions |
| The phase is `VersionUnsupported` and `status.message` starts with `No release image is configured for OpenShift <version>` | The platform has no release for this value. A new cluster is not created, and an existing cluster keeps its version | Choose another version, or ask your platform administrator to add it |
| The phase is `ReleaseImageInvalid` and `status.message` says that the release was rejected | The platform rejected the release of the requested version. Nothing progresses until the version changes. An existing cluster keeps running its version | Change `version` back, or to another version. If the version should work, ask your platform administrator |
| The API rejects a group under `access.groups` | The group name is reserved for platform access, or the role is not `view`, `edit`, `admin` or `customer-admin` | See [Access Grants](#access-grants) |

## What's Next?

- [Connect to an OpenShift Cluster](connect-to-openshift-cluster.md) - Join the mesh, open the console and sign in
- [Create a Project](create-project.md) - Create projects for teams on the new cluster
- [Create an IAM Group](create-iam-group.md) - Set up group-based access to the cluster
- [Provision a Virtual Machine](provision-virtual-machine.md) - Deploy VMs alongside your cluster
- [Add a Node Pool to an OpenShift Cluster](add-openshift-node-pool.md) - Add nodes of another size, or scale a node pool
