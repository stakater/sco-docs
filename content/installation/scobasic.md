# `scobasic` Installation

Install Stakater Cloud Orchestrator onto a cluster you already run.

## When to use this variant

`scobasic` adds SCO to an **existing** OpenShift cluster. It does not bring up
the underlying platform layer — it expects your cluster to already provide
storage and load balancing, and it installs a smaller set of components on top.

`scobasic` is the variant for installing SCO on your own cluster, and the one
the distribution registry carries. The other variant, `hosting`, builds a
dedicated cluster from scratch, including storage and the platform networking
layer. Stakater installs it on Stakater-managed hubs; it is not available from
the distribution registry.

!!! warning "This variant installs neither storage nor load balancing"
    **`scobasic` deploys neither a storage layer nor load balancing.** A working
    RWO StorageClass and working `LoadBalancer` Services must already exist
    before you begin. This is the single most common reason a `scobasic`
    installation fails.

## Prerequisites

In addition to the [general prerequisites](prerequisites.md):

| Requirement | Notes |
|---|---|
| OpenShift 4.19+ | 4.20 and 4.21 are tested. On versions other than 4.21 and 4.22, `ksp up` prints a warning and continues. With `ksp` v2.8.4 or earlier it stops instead, and needs `--skip-openshift-version-check` — see [OpenShift version](prerequisites.md#openshift-version) |
| `cluster-admin` | the installation creates namespaces, custom resources, operators and role bindings |
| A working RWO StorageClass | **you provide this**. The cluster also needs a default StorageClass — see [Storage](#storage) |
| Working `LoadBalancer` Services | **you provide this** |
| Wildcard DNS for `*.<apps-domain>` | platform routes are templated from it |
| Wildcard DNS for `*.public.<base>` | **you create this after installing**, and before you create the first organization. `<base>` is `<apps-domain>` without its leading `apps.`. The sign-in pages and the SCO console are served there. See [Certificates and DNS](#certificates-and-dns) |
| Outbound access to the Stakater registry | charts and packages are pulled during installation |
| The single sign-on address reachable from inside the cluster | **only if you will create hosted clusters** — see below |

### Storage

Check before installing, not after:

```bash
oc get storageclass
oc get pvc -A | grep -v Bound     # anything here is a warning sign
```

Several components are held back until storage is confirmed healthy. A degraded
storage backend does not produce loud errors — it produces **absent**
components, which reads as "the installation did nothing".

The cluster also needs a **default** StorageClass, because some platform
components request a volume without naming a class. `oc get storageclass` shows
`(default)` next to the default class. If no class has it, make a healthy RWO
class the default:

```bash
oc patch storageclass <name> -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

From `ksp` v2.10.0, `ksp up` checks for a default class before it changes
anything. See [Pre-flight checks](openshift.md#pre-flight-checks).

### If you will create hosted clusters

A hosted cluster verifies single sign-on **from inside its own network**, not from
the cluster hosting it. So the address you publish for single sign-on has to be
reachable from the machines that make up the hosted cluster.

On most networks it already is, and there is nothing to do here. Check in advance
if any of these are true, because the failure is quiet and its error message
points somewhere unhelpful:

- the address resolves to a load balancer in front of the cluster that does not
    route traffic back into it
- the hosted cluster's machines sit on a different network from the address they
    are given
- traffic leaving the cluster addressed to the cluster's own published address is
    dropped rather than looped back

**To check it, and to find the address to use if it is not reachable**, look at
where single sign-on is actually served from inside the cluster:

```bash
# 1. find the route serving your single sign-on host name
oc get route -A | grep <sso-host-name>

# 2. find which nodes run the routers that serve it, and their addresses
oc get pods -n openshift-ingress -o wide
oc get nodes -o wide
```

The node addresses in step 2 are what the hosted cluster's machines can reach.
If they cannot reach the published address, create a DNS record that resolves
your single sign-on host name to **all** of those node addresses, visible to the
hosted cluster's machines. Where that record lives depends on what serves DNS for
them — a split view on an internal resolver and a private zone are both common.

Two things to get right:

- **Use every node address that runs a router, not just one.** If a router moves
    to another node and the record names only the node it used to be on, single
    sign-on breaks again with the same unhelpful message.
- **Do not change the published address itself.** It has to keep matching what
    the identity provider issues, or verification fails for a different reason.

Verify it before creating a hosted cluster, by resolving the name against the
resolver the hosted cluster's machines will use:

```bash
dig +short @<their-resolver> <sso-host-name>
```

If that returns the node addresses rather than the public one, you are done. If
you skip this and it turns out to matter, the symptom is described under
[Troubleshooting](#a-hosted-clusters-console-has-no-single-sign-on-button).

### If your storage is node-local

Storage backed by disks on individual nodes — rather than a shared array — works,
but it constrains two things you should know about before relying on them.

**Hosted cluster control planes must be single-replica.** A three-replica control
plane database cannot be scheduled when the storage is node-local and is not
present on every node. The volumes are never all bound, the platform waits for
all of them rather than for a majority, and the hosted cluster's API server is
never created. The cluster stops with no obvious cause. Set this on the
`KubeStackConfig` claim. It applies to every hosted cluster created on this
cluster, not to one:

```yaml
spec:
  parameters:
    openshiftCluster:
      internal:
        controllerAvailabilityPolicy: SingleReplica
```

Check your coverage before assuming you do not need it — storage present on two
of three nodes is enough to stall the cluster and not enough to be obvious:

```bash
oc get storageclass <name> -o jsonpath='{.provisioner}{"\n"}'
oc get pvc -A | grep -v Bound        # anything pending here is the symptom
```

**Virtual machines cannot move between nodes while running.** RWO volumes are
bound to one node, so a running machine using them cannot be migrated — the
request is refused because the volume is not shared. This is a property of the
storage rather than a setting you can change. If moving running machines matters,
use a storage class that supports shared access for those volumes.

### Load balancing

The platform needs `LoadBalancer` Services to be assignable. On a cloud
provider this is usually already true. **On bare metal it is not** — install and
configure MetalLB, with an address pool, before you begin:

```bash
oc get svc -A | grep -i pending          # should be empty before you start
oc get ipaddresspools.metallb.io -A      # if using MetalLB
```

### Address budget

A default `scobasic` installation needs about **three** load balancer addresses.
The platform mesh is off by default on `scobasic`. With the mesh on, the total is
about **seven**.

The mesh provides connectivity to clusters that are not directly reachable. If
your cluster's API and applications are already reachable by the people and
systems that need them, you do not need it.

### Capacity

Keep this free on the cluster for SCO, on top of OpenShift itself and the
workloads you provide through SCO:

| | CPU (vCPU) | Memory (GB) |
|---|---|---|
| **Minimum** | 20 | 40 |
| **Recommended** | 24 | 64 |

The minimum is what the SCO pods request; below it some SCO pods will not
start. The recommended size covers every part at its peak at the same time.
Both are measured on a cluster that runs `scobasic`; see
[Resource footprint](footprint.md) for the breakdown, limits and storage.

`scobasic` does not install OpenShift's storage or its control plane. Size
OpenShift and your storage from Red Hat's documented requirements, then add the
SCO figures and room for the hosted clusters and virtual machines you plan to
offer.

!!! warning "Red Hat's minimum control-plane size is too small for SCO"
    SCO adds several GB of memory use to the API server on each control-plane
    node. Give each control-plane node at least 8 vCPU and 32 GB; 48 GB is
    recommended. See [Control-plane nodes](footprint.md#control-plane-nodes).

If your storage is OpenShift Data Foundation on the same nodes, set its
`resourceProfile` to `lean`: the default profile requests substantially more
and will leave pods unscheduled on a three-node cluster.

## Preparing the claim files

`ksp up` applies three files. The claim structure and the description of each
field are on the [OpenShift Installation](openshift.md#step-2-prepare-claim-files)
page, which shows them for the `hosting` variant; the values below are the ones
for `scobasic`.

### KubeStackConfig claim

```yaml
apiVersion: cloud.stakater.com/v1alpha1
kind: KubeStackConfig
metadata:
  name: <cluster-name>
  namespace: ksp-system
spec:
  parameters:
    name: <cluster-name>
    variant: scobasic          # <- the variant (also the default when omitted)
    platform: ocp
    domain: <apps-domain>

    namespaces:
      logging: logging
      monitoring: monitoring
      platform: platform-system

    network:
      clusterDomain: cluster.local
      podCIDR: <pod-cidr>
      serviceCIDR: <service-cidr>

    certificate:
      type: byo                # <- required on your own domain
      clusterIssuer: <cluster-issuer>

    dns:
      type: byo                # <- required on your own domain

    openshiftCluster:
      internal:
        baseDomain: <hosted-cluster-domain>   # <- required with dns.type: byo
```

Keep the `certificate` and `dns` blocks. Without them the platform tries to
issue certificates and create DNS records through Stakater's own DNS, which
cannot work on your domain. With `dns.type: byo` the claim must also name the
domain for hosted OpenShift clusters, `openshiftCluster.internal.baseDomain`,
even if you do not plan to create any. See
[Certificates and DNS](#certificates-and-dns).

### KubeStackPlus claim

```yaml
apiVersion: cloud.stakater.com/v1alpha1
kind: KubeStackPlus
metadata:
  name: <cluster-name>-ocp-scobasic
  namespace: ksp-system
spec:
  providerConfigRef:
    name: kubernetes-provider
  parameters:
    variant: scobasic
    platform: ocp
    excludedAddons: []
```

### Environment configuration

Passed with `--environment-config`. For `scobasic` this is where you tell the
platform which storage class to use and, if applicable, your load balancer
address range:

```yaml
name: cluster-defaults

clusterDefaults:
  baseDomain: "<apps-domain>"
  rhbkUrl: "rhbk.<apps-domain>"
  variant: "scobasic"
  platform: "ocp"

  storage:
    persistentStorageClassName: "<your-storage-class>"

  metallb:
    l2Advertisement:
      enabled: true
      addressRanges:
        - "<range-start>-<range-end>"
    bgp:
      enabled: false
```

`baseDomain` and `rhbkUrl` are required. From `ksp` v2.10.0, `ksp up` stops
before it changes anything when one of them is missing or empty. See
[Pre-flight checks](openshift.md#pre-flight-checks).

### Organization platform config

Every organization reads the EnvironmentConfig `organization-platform-config`.
It is required: without it no organization can be created. It also turns the
optional organization integrations on: an AWS Organizational Unit per
organization, Azure AD SSO for organization admins, outbound email (SMTP) for the
organization realms, and audit. For `scobasic` all of them are usually off:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: organization-platform-config
data:
  aws:
    enabled: false
  azuread:
    enabled: false
  smtp:
    enabled: false
  audit:
    enabled: false
```

The platform creates it with every integration off; you do not apply it. To
turn an integration on, put its settings in the override for the
`crossplane-environment-config` addon (add them to that object if you already
have one). Editing `organization-platform-config` directly does not last: the
platform renders it again from these values.

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: <cluster-name>-crossplane-environment-config-addon-env-override
  labels:
    crossplane.io/composite: <cluster-name>
    kubestack.stakater.com/addon-name: crossplane-environment-config
    kubestack.stakater.com/config-kind: kubestack-plus-env
    kubestack.stakater.com/config-scope: addon
    kubestack.stakater.com/domain: <apps-domain>
    kubestack.stakater.com/name: <cluster-name>
data:
  SCOBASIC-OCP-VALUES: |
    organizationPlatformConfig:
      data:
        smtp:
          enabled: true
          # ...the settings this integration needs
```

With a platform version that does not create it yet, save the first file above
as `organization-platform-config.yaml` and apply it yourself
(`kubectl apply -f organization-platform-config.yaml`) before you create the first
organization.

### Where each value comes from

| Value | How to obtain it |
|---|---|
| `<cluster-name>` | Yours to choose. Short and stable — it names the identity realm and appears in generated resources. |
| `<apps-domain>` | `oc get ingresses.config cluster -o jsonpath='{.spec.domain}'` |
| `<pod-cidr>` | `oc get network.config cluster -o jsonpath='{.spec.clusterNetwork[*].cidr}'` |
| `<service-cidr>` | `oc get network.config cluster -o jsonpath='{.spec.serviceNetwork[*]}'` |
| `<cluster-issuer>` | The name of the cert-manager `ClusterIssuer` you create — see [Certificates and DNS](#certificates-and-dns). With a private CA and certificate files, leave `clusterIssuer` out — see [Private Certificate Authority](private-ca.md) |
| `<hosted-cluster-domain>` | A domain whose DNS records you can create. Hosted OpenShift clusters get their names under it. The cluster domain without its `apps.` prefix works — see [Certificates and DNS](#certificates-and-dns) |
| `<your-storage-class>` | `oc get storageclass` — an RWO class |
| `<range-start>` / `<range-end>` | A free address range you own |

!!! warning "The network values must match the cluster"
    Placeholder CIDRs that look plausible are not good enough. Incorrect values
    produce components that start but cannot reach each other, and nothing
    reports an error.

## Certificates and DNS

The platform does not bring a certificate authority or DNS provider for your
domain. It uses one certificate issuer that you provide.

For an overview of every setting and every case, see
[DNS and Certificates](dns-and-certificates.md).

!!! warning "Do not install cert-manager yourself"
    The platform installs and manages cert-manager. A second cert-manager on the
    cluster, for example the cert-manager Operator for Red Hat OpenShift,
    conflicts with it. If the cluster already runs cert-manager, contact us
    before installing.

1. Choose the cert-manager `ClusterIssuer` that will issue certificates for
   `<apps-domain>`. Use either ACME with a DNS-01 solver for your DNS provider,
   or a CA issuer backed by your own certificate authority. The platform's
   router certificate is a wildcard, so ACME HTTP-01 does not work. You create
   the issuer in the last step, after `ksp up` has run.
1. Set its name in the claim as `certificate.clusterIssuer`, with
   `certificate.type: byo`. The platform then requests and renews all of its
   certificates through that issuer.
1. Set `dns.type: byo`. You keep ownership of DNS records. The `*.apps` wildcard
   and `api` records already exist on an installed cluster, but you must add one
   more: `*.public.<base>` (if `<apps-domain>` is `apps.example.com`, that is
   `*.public.example.com`), pointing to the `LoadBalancer` address of the
   platform's second router, `router-public-<cluster-name>`. The router is created during the installation, so
   add the record once `ksp up` has run:

    ```bash
    oc get svc router-public-<cluster-name> -n openshift-ingress
    ```

    Until the record exists, the SCO console
    (`https://cloud-orchestrator.public.<base>`) and the sign-in pages do not
    load. Add the record before you create the first organization: an
    organization created while the record is missing does not get a working
    Vault, see
    [A new organization stays not ready because of its Vault](#a-new-organization-stays-not-ready-because-of-its-vault).
    `*.public` does not mean the router faces the internet; see
    [Private Certificate Authority](private-ca.md) for the full list of names
    and records.

1. Set `openshiftCluster.internal.baseDomain` to a domain whose DNS records you
   can create. Every hosted OpenShift cluster gets its names under that domain:
   `api.<cluster>.<hosted-cluster-domain>` and
   `*.apps.<cluster>.<hosted-cluster-domain>`. You create those two records for
   each cluster, see [DNS records](private-ca.md#dns-records). The cluster
   domain without its `apps.` prefix is a good choice: for `apps.example.com`
   that is `example.com`.

    ```yaml
    openshiftCluster:
      internal:
        baseDomain: <hosted-cluster-domain>
    ```

    The field is required with `dns.type: byo`, also on a cluster where nobody
    creates hosted clusters. From `ksp-system` 0.0.53 on, the platform does not
    accept a claim that has `dns.type: byo` and no base domain, see
    [Troubleshooting](#the-claim-reports-dnstype-is-byo). Earlier releases
    accept the claim, but give hosted clusters names under a domain that is
    not yours, so you cannot create their records.

    Choose the domain before the first hosted cluster exists. It is part of the
    name of every hosted cluster on this cluster.

1. Once `ksp up` has run, create the `ClusterIssuer`. The platform installs
   cert-manager during the installation, so on a new cluster you cannot create
   the issuer earlier. Wait until cert-manager is running, then apply your
   issuer and check that it becomes ready:

    ```bash
    oc get pods -n cert-manager
    oc apply -f cluster-issuer.yaml
    oc wait clusterissuer/<cluster-issuer> --for=condition=Ready --timeout=120s
    ```

    A `ClusterIssuer` reads its Secrets, such as a CA key pair or DNS provider
    credentials, from the `cert-manager` namespace. Until the issuer is ready,
    the platform's certificates stay pending, and the SCO console and the
    sign-in pages do not load. Once it is ready the certificates are issued; you
    do not need to run `ksp up` again.

If your issuer is backed by a private CA that clients do not trust by default,
also set `certificate.privateCA: true` and pass the root CA to `ksp up` with
`--trusted-ca`. Decide this before installing; it cannot be turned on later.

If your private CA hands out certificates but cannot act as an issuer, you can
install one certificate as files instead and leave out `clusterIssuer`. See
[Private Certificate Authority](private-ca.md), which also covers the names the
certificate needs and the DNS records you create.

!!! tip "Already installed without these blocks?"
    If `oc get clusterissuer letsencrypt` reports a missing `aws-dns-creds` secret,
    the claim is still on the default mode. Create your `ClusterIssuer`, add the
    `certificate` and `dns` blocks and `openshiftCluster.internal.baseDomain` to
    `kubestack-config-claim.yaml`, and re-apply
    it with `oc apply -f kubestack-config-claim.yaml`. You do not need to run
    `ksp up` again, and you do not need AWS credentials.

### Keeping the default router and API server certificates

!!! note "Needs `ksp-system` 0.0.60 or later"
    The two fields below are available from 0.0.60 on. Upgrade first, see
    [Upgrading the platform](#upgrading-the-platform).

In this mode the platform also points the default router and the API server
at the certificate it uses. To keep the certificates they serve today, add two
fields to the `certificate` block when you set `certificate.type: byo`:

```yaml
certificate:
  type: byo
  clusterIssuer: <your-cluster-issuer>
  patchDefaultIngress: false   # leave the default router's certificate alone
  patchApiServer: false        # leave the API server's certificates alone
```

- Each field works on its own. Leave a field out, or set it to `true`, and the
  platform configures that part as before.
- On a cluster with a hosted control plane, set `patchApiServer: false`. The
  API server certificate of such a cluster is set on its `HostedCluster` on the
  hosting cluster, and the cluster rejects the change from inside. See
  [Private Certificate Authority](private-ca.md#on-a-cluster-with-a-hosted-control-plane).
- Both fields need `certificate.type: byo`.
- The router that serves the platform's addresses under `*.apps.<base>` must
  then present a certificate that is valid for them.
- Set the fields when you first switch to `byo`. Setting a field to `false`
  later does not undo what the platform already configured: the default router
  and the API server keep the platform certificate until you change them
  yourself.

The platform still issues its own certificates, including
`cluster-certificate` in `openshift-ingress` for its second router. If you
already keep a certificate of your own in a Secret named `cluster-certificate`
in `openshift-ingress`, rename it first: the platform writes to that Secret.

!!! warning "Used the override from an earlier version of this page?"
    Earlier versions of this page turned the same behaviour off with an
    `EnvironmentConfig` named
    `<cluster-name>-ocp-cluster-certificates-scobasic-addon-env-override`.
    Once the two fields are in your claim, delete that object with
    `oc delete environmentconfig` and its name.
    Do not keep both. If you install your own certificate without a
    `clusterIssuer` and set both fields to `false`, the platform has nothing
    left to configure here and removes this part. A leftover override keeps it
    instead, in a broken state: the Argo CD application
    `ocp-cluster-certificates-scobasic` reports a `ComparisonError`, and what
    the platform set up for the default router and the API server stays.
    Delete the override and the platform removes this part.

## Choosing how the secret store unseals

Decide this **before** the first installation — the choice is recorded permanently
the first time the secret store initialises.

See [Choosing the Platform Secret Store Unseal Method](openbao-unseal.md). For a
self-hosted or disconnected installation, the `static` method requires no cloud
account.

## Preparing the install secrets

`ksp up --extra-secrets extra-secrets.yaml` creates these Kubernetes Secrets
before it installs anything. For `scobasic` the file holds two secrets:

```yaml
secrets:
  - name: "ghcr-helm-repo"
    namespace: "crossplane-system"
    type: "Opaque"
    labels:
      app.kubernetes.io/component: "ghcr-helm-repo"
      app.kubernetes.io/name: "crossplane-system"
    data:
      enableOCI: "true"
      name: "ghcr-helm-repo"
      type: "helm"
      url: "<gitopsChartsUrl from registry-secret.yaml>"
      username: "<registry username>"
      password: "<registry token>"

  - name: "openbao-unseal-key"
    namespace: "stakater-openbao"
    type: "Opaque"
    data:
      current: "<32-byte key, base64>"
```

Write every value as plain text. The installer encodes it for Kubernetes, so do
not base64-encode the values yourself.

| Secret | Purpose | Values |
|---|---|---|
| `ghcr-helm-repo` | Registry credentials the platform uses to pull the charts it installs after the initial installation | The same username and token as in `registry-secret.yaml` (see [Prepare Registry Credentials](openshift.md#step-3-prepare-registry-credentials)). Set `url` to the same value as `gitopsChartsUrl` in that file. Keep `enableOCI`, `name` and `type` exactly as shown |
| `openbao-unseal-key` | The key the platform secret store unseals with | Needed only with the `static` unseal method. Generate it and back it up as described in [Choosing the Platform Secret Store Unseal Method](openbao-unseal.md) |

!!! warning "Keep this file"
    Store `extra-secrets.yaml` somewhere safe after the installation. If one of
    these secrets is lost later, you rebuild it from the same values. See
    [An installation secret is missing](#an-installation-secret-is-missing).

## Installing

```bash
ksp prerequisites --variant scobasic

ksp up \
  -c   kubestack-config-claim.yaml \
  -f   kubestack-plus-claim.yaml \
  --environment-config env-config.yaml \
  --extra-secrets      extra-secrets.yaml \
  --registry-secret    registry-secret.yaml \
  --timeout 15m
```

Add `--brownfield` if the cluster already has Argo CD or Crossplane. Without it
the command stops rather than installing over an existing partial stack — which
is the common case for `scobasic`, since the variant exists for clusters that
are already in use.

From `ksp` v2.10.0, `ksp up` first checks your files and the cluster. When a
check fails it lists what to fix and stops before it changes anything. See
[Pre-flight checks](openshift.md#pre-flight-checks).

### Using an existing Argo CD

By default, `ksp up` installs the OpenShift GitOps operator and an Argo CD
instance in `openshift-gitops`, and the platform delivers every component
through that instance. If the cluster already runs OpenShift GitOps and you
want the platform to use your Argo CD instead, make three changes.

**1. Make your instance cluster-scoped.** The platform installs operators,
CRDs and other cluster-scoped resources through Argo CD, which a
namespace-scoped instance cannot manage. Add your instance's namespace to the
`ARGOCD_CLUSTER_CONFIG_NAMESPACES` environment variable on the OpenShift GitOps
operator's Subscription (see the OpenShift GitOps documentation on
cluster-scoped instances). Skip this if your instance is the default one in
`openshift-gitops`, which is cluster-scoped already.

**2. Point the KubeStackPlus claim at your instance**, and stop the platform
from installing its own:

```yaml
spec:
  parameters:
    variant: scobasic
    platform: ocp
    gitopsNamespace: <your-argocd-namespace>
    excludedAddons:
      - rh-openshift-gitops-operator
```

Excluding `rh-openshift-gitops-operator` also excludes the platform's Argo CD
instance, which depends on it. `gitopsNamespace` makes the platform create its
Argo CD Applications and AppProjects in your instance's namespace.

**3. Add two flags to the `ksp up` command above:**

```bash
  --brownfield \
  --argocd-namespace <your-argocd-namespace>
```

`--argocd-namespace` tells `ksp up` where to create the repository credential
(`ksp-up-registry-auth`) your Argo CD needs to pull the platform's charts.

Current limitations:

- `ksp up` recognises an existing Argo CD instance only in `openshift-gitops`.
  If your instance is in another namespace, contact us before installing.
- The multi-tenancy component's namespace webhook may refuse namespaces your
  Argo CD creates. See
  [Namespaces are refused without a tenant label](#namespaces-are-refused-without-a-tenant-label).

## Verifying

```bash
ksp status
oc get kubestackconfig,kubestackplus -A
oc get co | grep -v "True.*False.*False"     # any output = a degraded cluster operator
```

Installation is staged — operators, then their instances, then configuration —
so allow several minutes before drawing conclusions.

| Check | Expected |
|---|---|
| `KubeStackConfig` / `KubeStackPlus` | both ready |
| Cluster operators | none degraded |
| Secret store | unsealed |
| Platform components | the large majority healthy |

List the components that are not `Synced` and `Healthy`:

```bash
oc get applications.argoproj.io -A | grep -v -E 'Synced\s+Healthy'
```

Compare the result with the two sections below. A component that is still
`OutOfSync` long after the others have settled is a different case, see
[An Application failed during the installation and stays that way](#an-application-failed-during-the-installation-and-stays-that-way).

### Components that need input before they can become healthy

Some components integrate with services **you** provide, and stay unhealthy
until you supply them. This is expected, and is not a failed installation.

| Component | Needs |
|---|---|
| Source control integration | A token for your source control provider |
| Uptime monitoring | Configuration for your monitoring service |
| Backup | Object storage credentials and a bucket |

If you do not intend to use one, exclude it rather than leaving it unhealthy —
a permanently unhealthy component is indistinguishable at a glance from a broken
one:

```yaml
spec:
  parameters:
    excludedAddons:
      - <component-name>
```

Start with `excludedAddons: []` and let the installation tell you what your
cluster cannot satisfy. Copying an exclusion list from elsewhere hides real
problems.

### Components that are unhealthy on every `scobasic` install

These stay unhealthy. They are known issues on our side, not something wrong
with your cluster, and nothing else depends on them. Leave them as they are; in
particular, do not create the secrets they are missing.

Which ones you see depends on the `ksp-system` release the cluster runs.
`helm list -n ksp-system` shows it.

**On `ksp-system` 0.0.57, 0.0.60 and 0.0.61**, three components are `Synced` and
`Degraded`:

| Component | What you see | Why |
|---|---|---|
| `rhbk-config` | `Degraded` on the ExternalSecret `<cluster-name>-realm-creds` and its PushSecret | It reads client secrets for the cluster's own sign-in realm from the platform secret store. On `scobasic` nothing puts them there. |
| `rh-group-sync-operator-config` | `Degraded` on the ExternalSecret `azure-group-sync` and its PushSecret | Group sync from Microsoft Entra ID, which `scobasic` does not use. |
| `vault-oidc-config` | `Degraded` on the ExternalSecret `vault-oidc-config-sso-client-secret` and its PushSecret | It reads the client secret for single sign-on to the platform secret store. On `scobasic` nothing puts it there. |

In each of them the ExternalSecret reports "could not get secret data from
provider" and the PushSecret "could not get source secret".

Because of these, `oc get kubestackplus` keeps reporting `READY False`, with
this message:

```text
Unready resources: app-rh-group-sync-operator-config, app-rhbk-config, and app-vault-oidc-config
```

Check that it names only these three. This is the list for a cluster installed
with `aws.enabled: false` on the `KubeStackConfig` claim and with the platform
mesh off. The message names only components that are not healthy. A component
that is `OutOfSync` but `Healthy` is not in it, so also look at the list of
Applications under [Verifying](#verifying).

**On `ksp-system` 0.0.56 and older**, five components are unhealthy, and the
message names these five:

| Component | What you see | Why |
|---|---|---|
| `crossplane-observability`, `openbao-observability` | `OutOfSync` / `Missing`, sync error "one or more synchronization tasks are not valid" | They include a monitoring dashboard whose type `scobasic` does not install. Fixed in `ksp-system` 0.0.57, where their alerts and scrape configuration apply. |
| `rh-openshift-gitops-instance` | `Degraded` on the ExternalSecrets `argocd-entra-oidc` and `keycloak-client-secret` | Sign-in through Stakater's own identity provider, which `scobasic` does not use. The Argo CD local admin login works. Fixed in `ksp-system` 0.0.57. |
| `rhbk-config` | `Degraded` on `<cluster-name>-cluster-sso-oidc`, `<cluster-name>-realm-creds` and their PushSecrets | The first is the same sign-in path as above and is fixed in `ksp-system` 0.0.57. `realm-creds` is the row in the table above. |
| `rh-group-sync-operator-config` | `Degraded` on the ExternalSecret `azure-group-sync` and its PushSecret | Group sync from Microsoft Entra ID, which `scobasic` does not use. |

**With the AWS integration on.** Unless the `KubeStackConfig` claim sets
`aws.enabled: false`, the platform also installs
`crossplane-provider-aws-config`. It is `Degraded` on `stakater-aws-config-es`
when you provide no AWS credentials. With `aws.enabled: false` it is not
installed.

### Verify single sign-on explicitly

Single sign-on spans several components, and a partial result is easy to miss —
the components can look healthy while logging in does not work:

```bash
oc get co authentication
oc get oauth cluster -o jsonpath='{.spec.identityProviders[*].name}{"\n"}'
```

An empty result means OpenShift has no identity provider configured, whatever
else reports healthy. Confirm you can log in to the console before considering
the installation complete.

## Service APIs

A `scobasic` cluster serves the platform's service APIs, but a few of them depend
on infrastructure this variant does not install, and one needs a recent package.
Check this table before promising a capability to a tenant.

`User` and `Group` claims only become Ready from `ksp-system` 0.0.60 on. On an
older release, see
[Users and groups are created but never become Ready](#users-and-groups-are-created-but-never-become-ready).

| API | On `scobasic` | What it needs |
|---|---|---|
| `Organization`, `Project`, `User`, `Group` | Works | Nothing extra |
| `Mesh` | Works once the platform mesh is on | `meshPlatform.enabled: true` on the `KubeStackConfig` claim. It is off by default on `scobasic`. With `dns.type: byo`, also create its [DNS records](private-ca.md#records-for-the-platform-mesh) |
| `OpenShiftCluster` | Works | OpenShift Virtualization and the hosted control plane operator (multicluster engine) on the cluster. `scobasic` installs neither |
| `VirtualMachine` | Works | OpenShift Virtualization on the cluster. `scobasic` does not install it |
| `Postgres` | Works when the cluster has a StorageClass named `ocs-storagecluster-ceph-rbd` | OpenShift Data Foundation block storage. `scobasic` does not install it. See below |
| `S3Bucket` | Does not provision | OpenShift Data Foundation object storage. `scobasic` does not install it |
| `Vault`, `MeshRouter` | Not yet validated | — |

### `Postgres`

The database volumes always ask for the StorageClass
`ocs-storagecluster-ceph-rbd`, the block storage class of OpenShift Data
Foundation. The `Postgres` claim has no field to choose another class, and
`scobasic` does not install OpenShift Data Foundation. Check that the class
exists before you offer this API:

```bash
oc get storageclass ocs-storagecluster-ceph-rbd
```

Without it, the volumes of every database stay `Pending` and no database
starts, while the claim can still report `Ready`. The volumes are in the
project's database namespace, whose name ends in `-databases`:

```bash
oc get pvc -A | grep -- '-databases'
oc describe pvc <name> -n <namespace>
```

The events of a pending volume name the missing StorageClass. Either run
OpenShift Data Foundation with block storage on the cluster, or do not offer
this API to tenants on a `scobasic` install.

Current `scobasic` installs ship a working package. Older ones (before
`sco-package-database` `0.0.6`, which carries `postgres-database` `0.0.13`) accept the
claim and then silently provision nothing: an empty namespace with no database, no
credentials and no connection details. On an older install, check what the cluster
runs before filing a fault:

```bash
oc get configuration.pkg.crossplane.io package-postgres-database \
  -o jsonpath='{.spec.package}'
```

Three things to expect even on a working package:

- **A claim that is not in a project builds no database, and can still report
  `Ready`.** The database is placed in the database namespace of the project the
  claim is in. Create the claim in the project that will use the database.
- **A claim with `meshAccess` set stays `Ready=False` until the project's mesh
  access map exists.** It reports `Unready resources: <name>-access-map`. A claim
  without `meshAccess` becomes `Ready` on its own.
- **The managing operator cannot report instance status when the project network is
  isolated.** The cluster's status then reads as a status-extraction error even
  though the database is serving. Treat backup, failover and switchover as unproven
  in that configuration until the status probe can reach the pods.

Confirm the database directly:

```bash
oc get clusters.postgresql.cnpg.io <name> -n <namespace>
oc get pods -n <namespace>
```

The claim publishes its connection details under `status.connection` once the
database is up. The credentials are stored in the organization's Vault, and
`status.credentials` says where.

### `S3Bucket`

A bucket is requested from OpenShift Data Foundation object storage (the
`ocs-storagecluster-ceph-rgw` class for private buckets, `openshift-storage.noobaa.io`
for public ones). `scobasic` does not install OpenShift Data Foundation, so on a
cluster without it those classes do not exist. The claim may report success while no
bucket was ever created. Either run OpenShift Data Foundation with object storage on
the cluster, or do not offer this API to tenants on a `scobasic` install.

## Troubleshooting

The [OpenShift installation troubleshooting](openshift.md#troubleshooting)
section applies here too. These failure modes are specific to `scobasic`:

### The claim reports `dns.type is byo`

```bash
oc describe kubestackconfig <cluster-name> -n ksp-system
```

The conditions or events of the claim show an error that contains:

```text
dns.type is byo: set openshiftCluster.internal.baseDomain to a domain whose DNS this hub's owner publishes
```

The claim has `dns.type: byo` but does not name the domain for hosted OpenShift
clusters. From `ksp-system` 0.0.53 on, the platform stops there: it applies
nothing from the claim until the field is set. You see this on a new
installation, and after an upgrade of a cluster whose claim never had the
field.

Add the field to `kubestack-config-claim.yaml`, as described under
[Certificates and DNS](#certificates-and-dns), and apply the claim again:

```bash
oc apply -f kubestack-config-claim.yaml
```

!!! warning "Hosted clusters already exist?"
    The field decides the DNS names of every hosted OpenShift cluster on this
    cluster. If hosted clusters were created before the field was set, contact
    us before you set it.

### LoadBalancer Services stay pending

```bash
oc get svc -A | grep -i pending
```

`scobasic` does not install load balancing. On bare metal this means MetalLB is
missing, has no address pool, or the pool is exhausted. Check the pool has free
addresses — the platform needs about three, or seven with the mesh on.

### Components are absent rather than unhealthy

If parts of the platform are missing entirely rather than showing as unhealthy,
a dependency is being withheld. The usual cause is the secret store not having
unsealed: components that depend on it are never created, and their absence is
silent.

```bash
oc get pods -n stakater-openbao
```

See [the unseal guide](openbao-unseal.md) if it has not come up.

### Images or charts cannot be pulled

Pods stay in `ImagePullBackOff`, Argo CD reports "not found" for a chart
version, or pulls fail with `403` or `denied` although your registry token
works. The release you installed refers to an image or chart that is not
published to the distribution registry. Your token is fine; upgrade the
platform to a release that carries the fix, see
[Upgrading the platform](#upgrading-the-platform).

### Crossplane providers report `metadata.ownerReferences: Invalid value`

```bash
oc get providers.pkg.crossplane.io
```

Several providers show `HEALTHY False` with
`cannot apply provider package service account: ServiceAccount ... metadata.ownerReferences: Invalid value`.
This is a bug in Crossplane v2.4.1, which `ksp-system` 0.0.49 to 0.0.52 ship.
Upgrade to `ksp-system` 0.0.53 or later (Crossplane v2.4.3), see
[Upgrading the platform](#upgrading-the-platform). The providers recover by
themselves within about 20 minutes.

### Namespaces are refused without a tenant label

Argo CD (or another tool) fails to create a namespace with:

```text
admission webhook "vnamespace.kb.io" denied the request: '<user>' cannot 'create'
namespace '<name>' without label 'stakater.com/tenant'
```

The multi-tenancy component's namespace webhook runs in its original mode,
which refuses every namespace without a tenant label unless the caller is on
its privileged lists. Its newer mode only manages namespaces that carry a
tenant label: tenant members still cannot create other namespaces, and anyone
else with the permission to create namespaces, such as your own Argo CD, can.

Check that the override does not exist yet:

```bash
oc get environmentconfig <cluster-name>-multi-tenant-operator-addon-env-override
```

If it exists, contact us rather than replacing it. Otherwise, apply:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: <cluster-name>-multi-tenant-operator-addon-env-override
  labels:
    kubestack.stakater.com/config-scope: addon
    kubestack.stakater.com/addon-name: multi-tenant-operator
    kubestack.stakater.com/name: <cluster-name>
data:
  SCOBASIC-OCP-VALUES: |
    operators-installer:
      operators:
        - name: tenant-operator
          config:
            env:
              - name: EXPERIMENTAL_NAMESPACE_WEBHOOK_V2
                value: "true"
```

Within a few minutes the webhook restarts in the new mode. Check it, then sync
the failing Application again:

```bash
oc get deploy tenant-operator-webhook -n multi-tenant-operator \
  -o jsonpath='{.spec.template.spec.containers[0].env}'
```

`EXPERIMENTAL_NAMESPACE_WEBHOOK_V2` must show `true`. Do not add the
`stakater.com/tenant` label to the namespaces instead: that turns them into
tenant namespaces.

### Unhealthy Applications: do not delete them to retry

Deleting an Argo CD Application, or the `KubeStackConfig` or `KubeStackPlus`
claim, to make the platform reinstall a component does not retry it. It starts
deleting everything that component installed, including operators, and can
leave Applications stuck half-deleted. To re-apply a claim, use
`oc apply -f <claim-file>`, never `oc delete`. If an Application stays
unhealthy, collect its status and contact us:

```bash
oc get applications.argoproj.io <name> -n openshift-gitops \
  -o jsonpath='{range .status.resources[]}{.kind}/{.name} {.status} {.health.status} {.health.message}{"\n"}{end}'
```

### An installation secret is missing

The platform keeps a copy of the registry credentials from your install secrets
in its secret store, and reads them back from there. If both copies are lost,
for example after the secret store has been reset, Crossplane's Helm provider
can no longer pull charts. The signs are:

```bash
oc get externalsecrets.external-secrets.io ghcr-helm-repo -n crossplane-system   # SecretSyncedError
oc get pushsecrets.external-secrets.io ghcr-helm-repo -n crossplane-system       # Errored
oc describe pushsecrets.external-secrets.io ghcr-helm-repo -n crossplane-system  # "could not get source secret"
```

Re-create the secret. If you no longer have `extra-secrets.yaml`, copy the
values from the Argo CD repository credential that `ksp up` created from the
same registry credentials. The values are not printed:

```bash
NS=openshift-gitops   # or your Argo CD namespace, see "Using an existing Argo CD"
S=$(oc get secret -n "$NS" -l argocd.argoproj.io/secret-type=repository -o name | head -1 | cut -d/ -f2)
echo "copying from: $S"
oc create secret generic ghcr-helm-repo -n crossplane-system \
  --from-literal=enableOCI=true \
  --from-literal=name=ghcr-helm-repo \
  --from-literal=type=helm \
  --from-literal=url="$(oc get secret "$S" -n "$NS" -o jsonpath='{.data.url}' | base64 -d)" \
  --from-literal=username="$(oc get secret "$S" -n "$NS" -o jsonpath='{.data.username}' | base64 -d)" \
  --from-literal=password="$(oc get secret "$S" -n "$NS" -o jsonpath='{.data.password}' | base64 -d)"
oc label secret ghcr-helm-repo -n crossplane-system \
  app.kubernetes.io/component=ghcr-helm-repo app.kubernetes.io/name=crossplane-system
```

Check that `copying from:` names a single secret before you continue. If you
use your own Argo CD, its namespace may hold other repository credentials; set
`S=ksp-up-registry-auth` instead, the credential `ksp up` created there. If you
still have the file, use its values instead. If `oc create` reports that the
secret already exists, check it with `oc get secret ghcr-helm-repo -n crossplane-system -o yaml`;
delete it only if its values are wrong, then run the commands again.

After many failed attempts, the copy into the secret store can wait a long time
before it retries. Trigger it, then trigger the read-back:

```bash
oc annotate pushsecrets.external-secrets.io ghcr-helm-repo -n crossplane-system force-sync=$(date +%s) --overwrite
sleep 20
oc get pushsecrets.external-secrets.io ghcr-helm-repo -n crossplane-system       # Synced
oc annotate externalsecrets.external-secrets.io ghcr-helm-repo -n crossplane-system force-sync=$(date +%s) --overwrite
sleep 10
oc get externalsecrets.external-secrets.io ghcr-helm-repo -n crossplane-system   # SecretSynced, READY True
```

### A hosted cluster's console has no single sign-on button

The hosted cluster is healthy and you can still reach it with the administrator
credentials, but its console offers only the built-in username and password form.
Check the cluster's own view first:

```bash
oc get hostedcluster <name> -n hypershift-<name> \
  -o jsonpath='{range .status.conditions[?(@.type=="ValidIDPConfiguration")]}{.status} {.message}{"\n"}{end}'
```

If that reports `False` with a message about a TLS handshake, **the problem is
not TLS**. The platform verifies the identity provider from inside the hosted
cluster's own network, and that message is what a blocked or misdirected
connection looks like by the time it surfaces. Verification is deliberately
fail-closed: rather than configure a provider it could not reach, the platform
configures none at all. That is why the button is missing instead of the login
failing.

The usual cause is that the hosted cluster's machines cannot reach the identity
provider at its published address, while everything else about the network works.
Test it from inside the hosted cluster, not from your own machine, by starting a
short-lived pod there and making the request from it:

```bash
curl -s -o /dev/null -m 15 -w '%{http_code}\n' https://<issuer-host>/
```

A timeout there, while the same request succeeds from elsewhere, means the
machines are being sent to an address they cannot use — most often because the
published address resolves to something in front of the cluster that cannot route
back into it.

**Most networks are not affected.** If the machines can reach the published
address, there is nothing to configure.

Where they cannot, resolve the single sign-on host name — for the hosted
cluster's machines only — to the addresses of the nodes running the routers that
serve it. [If you will create hosted clusters](#if-you-will-create-hosted-clusters)
above gives the commands to find those addresses and what to check afterward.
The platform does not configure this for you, because what serves DNS to those
machines is part of your environment rather than part of the cluster.

### A new organization's API returns 401

The organization shows as ready, but every request to its API fails with
`401 Unauthorized`. That means the sign-in token was rejected, not that a role
is missing, which would return `403 Forbidden`. The usual cause is that the
cluster cannot reach the sign-in host name from inside, so it cannot fetch the
keys it needs to verify tokens. See
[Branded URLs: known pitfalls](branded-urls.md#known-pitfalls) for the cause, and
[step 2](branded-urls.md#step-2-portal-login) of that page for the in-cluster
check.

If the check returns `200` and only one user gets the `401`, check that the
user's email is verified. See
[User created but cannot log in](../troubleshooting/common-issues.md#user-created-but-cannot-log-in).

### A new organization stays not ready because of its Vault

A new organization stays `READY False` for more than about 15 minutes. Look at
its Vault, which runs in the namespace `<org>-secretstore`:

```bash
oc get organizations.infrastructure.stakater.com <org> -n kcp-sco-orgs
oc get pods,jobs -n <org>-secretstore
```

Two states are known, and the Job `openbao-init` in the second command tells
them apart. Other Jobs can exist in this namespace, for example a nightly
snapshot Job. Only `openbao-init` matters here.

- The Job `openbao-init` has not completed, and it has pods in the state
  `Error`. The Vault pods `<org>-bao-openbao-0` to `<org>-bao-openbao-2` can be
  missing, restarting or running. See
  [The first installation of the Vault failed](#the-first-installation-of-the-vault-failed).
- The Job `openbao-init` has completed and the three Vault pods run. See
  [The cluster asks for a version of External Secrets that is not served](#the-cluster-asks-for-a-version-of-external-secrets-that-is-not-served).

If neither matches, contact us with the output of both commands.

#### The first installation of the Vault failed

Search the logs of all pods of the setup Job, not only the newest one:

```bash
oc logs -n <org>-secretstore -l job-name=openbao-init --tail=-1 --prefix \
  --ignore-errors | grep -E 'already exists|permission denied|oidc discovery'
```

This state applies when the output contains:

```text
error: failed to create secret secrets "openbao-crossplane-token" already exists
```

Later pods of the same Job can end with `permission denied` instead. A pod
reports `error checking oidc discovery URL` when the Vault cannot reach the
sign-in address. If the output contains none of the three, contact us with the
output of the commands above.

The Job `openbao-init` sets up a new Vault. When the first installation of the
Vault fails, the Secret `openbao-crossplane-token` that the Job created stays
behind, and the Job of the next installation cannot create it again. The
platform retries the installation a few times and then stops. The organization
does not recover by itself. Do not delete the Secret yourself: when this was
tried, it did not repair the installation.

One trigger is known. The setup has to reach the organization's sign-in
address, `https://rhbk.public.<base>`. In an organization that is created
before the `*.public.<base>` record exists, the setup cannot reach it, and the
first installation fails. Adding the record afterwards does not repair the
organization.

Make sure the record exists, see [Certificates and DNS](#certificates-and-dns),
then contact us with the output of the commands above. To avoid this state,
add the record before you create the first organization.

This has happened once, on an installation of `ksp-system` 0.0.60 where the
organization was created before the record existed. 0.0.57 and 0.0.61 install
the same version of the Vault's chart (`openbao` 0.0.74).

#### The cluster asks for a version of External Secrets that is not served

The Vault runs, but its `ClusterSecretStore` is never created. This command
answers `NotFound`:

```bash
oc get clustersecretstores.external-secrets.io <org>-bao
```

Compare the API version that the EnvironmentConfig `cluster-defaults` names
with the versions the cluster serves:

```bash
oc get environmentconfigs.apiextensions.crossplane.io cluster-defaults \
  -o jsonpath='{.data.clusterDefaults.externalSecrets.apiVersion}{"\n"}'
oc get crd clustersecretstores.external-secrets.io \
  -o jsonpath='{range .spec.versions[?(@.served==true)]}{.name}{"\n"}{end}'
```

This state applies when the first command prints `external-secrets.io/v1` and
the second does not list `v1`. Otherwise contact us with the output of the
commands above.

A new installation writes this value before External Secrets is installed, and
at that moment it writes `external-secrets.io/v1`. The community External
Secrets operator, which the platform installs by default (v0.11.0), serves
`v1beta1` and not `v1`. Argo CD is meant to correct the value once External
Secrets runs. When it keeps the first value, the organization's Vault asks for
a `ClusterSecretStore` of a version the cluster does not have.

Restart the application controller of Argo CD. Use your Argo CD namespace
instead of `openshift-gitops` if the platform runs in your own Argo CD:

```bash
oc get pods -n openshift-gitops | grep application-controller
oc delete pod <application-controller-pod> -n openshift-gitops
```

In the one case seen, the first command printed `external-secrets.io/v1beta1`
about a minute after the restart, and the organization became ready shortly
after that.

This has happened on a new installation of `ksp-system` 0.0.57. 0.0.60 and
0.0.61 install the same version of the chart that writes the value
(`crossplane-environment-config` 0.2.2) and the same version of the operator.
On one new installation of 0.0.60 the value was `external-secrets.io/v1beta1`
without a restart.

### You joined the private network but nothing loads

The mesh client reports that it is connected, the peer list looks healthy, and
the routes for the cluster are listed against the peer that serves them — yet the
hosted cluster's console and API time out, both in the browser and from `curl`.

Confirm the shape of the failure first:

```bash
curl -sk -o /dev/null -m 20 \
  -w 'status %{http_code}  connect %{time_connect}s  total %{time_total}s\n' \
  https://<console-host>/
```

A connection that reaches the server and then stalls, rather than one that is
refused, points at packet size rather than at access. Look at the connection
while it is hanging:

```bash
ss -tin dst <address>
```

If the connection is established, `bytes_acked` is above zero, `rcv_ooopack` is
above zero and the receive queue is empty, then your request arrived and was
acknowledged, but part of the reply never did. Small packets are getting through,
and large ones are being discarded silently.

This happens when the size limit on the mesh interface is larger than what the
path your traffic actually takes can carry. The connection opens, because the
handshake is small. It then stops during the security negotiation, because the
server's certificate is the first large reply. Lower the limit and reconnect:

```bash
netbird up --mtu 1180
```

Then repeat the request. It should now succeed in about a second.

**Most networks are not affected.** The default suits ordinary connections. Paths
that add their own wrapping — a relay, a corporate virtual private network, a
tunnel between sites — leave less room, and the shortfall only shows up on large
replies. If your environment differs from the one the cluster was built on, check
this before investigating access rules or single sign-on.

The platform's mesh router already limits packet size on its side (to 1200 bytes by
default), which covers replies coming back through it. The setting above applies
to the machine you are connecting from, and is still needed when the path between
you and the mesh is the narrow part.

### An Application failed during the installation and stays that way

Long after the installation, a component is still `OutOfSync`. Its health can
be `Healthy` or `Missing`:

```bash
oc get applications.argoproj.io -n openshift-gitops | grep OutOfSync
```

Use your Argo CD namespace instead of `openshift-gitops` if the platform runs
in your own Argo CD. Look at the last sync of the Application:

```bash
oc get applications.argoproj.io <name> -n openshift-gitops \
  -o jsonpath='{.status.operationState.phase}: {.status.operationState.message}{"\n"}'
```

This entry applies when the answer starts and ends like this. It can name API
groups in the middle:

```text
Failed: one or more synchronization tasks are not valid (retried 5 times).
```

The resources that could not be applied say why:

```bash
oc get applications.argoproj.io <name> -n openshift-gitops \
  -o jsonpath='{range .status.operationState.syncResult.resources[?(@.status=="SyncFailed")]}{.kind}/{.name}: {.message}{"\n"}{end}'
```

Each line says that the Kubernetes API could not find a resource type, or one
version of it, for example:

```text
ClusterSecretStore/stakater-cluster-secret-store: The Kubernetes API could not find external-secrets.io/ClusterSecretStore for requested resource stakater-external-secrets-operator/stakater-cluster-secret-store. Make sure the "ClusterSecretStore" CRD is installed on the destination cluster.
```

Argo CD applied the component before another component had installed the
resource types it uses. It tried five times in about ten minutes and then
stopped. The resource types arrived later, but automatic sync does not try the
same chart version again, so the component stays as it is until someone starts
a sync.

Which component loses this race differs from one installation to the next. It
has happened to `external-secrets-instance`, `crossplane-provider-vault-config`
and `multi-tenant-operator-config`, on new installations of `ksp-system`
0.0.56, 0.0.57 and 0.0.60. No release prevents it yet.

Start one sync by hand:

```bash
oc patch applications.argoproj.io <name> -n openshift-gitops --type merge \
  -p '{"operation":{"initiatedBy":{"username":"admin"},"sync":{"prune":true,"syncOptions":["CreateNamespace=true"]}}}'
```

`initiatedBy` only records who started the sync. `prune` and `syncOptions`
repeat the Application's own sync policy. A few components have more options.
If this command prints more than `CreateNamespace=true`, add what it prints to
the `syncOptions` list of the patch:

```bash
oc get applications.argoproj.io <name> -n openshift-gitops \
  -o jsonpath='{.spec.syncPolicy.syncOptions}{"\n"}'
```

Within about a minute the Application is `Synced` and `Healthy`:

```bash
oc get applications.argoproj.io <name> -n openshift-gitops
```

Check for this before you investigate other errors, because a component in
this state holds back the ones that need it. While `external-secrets-instance`
is in this state, for example, the ClusterSecretStore
`stakater-cluster-secret-store` is not created, and nothing that reads or
writes secrets through it can work.

On `ksp-system` 0.0.56 and older, `crossplane-observability` and
`openbao-observability` show a similar sync error for another reason, and a
sync does not help them. See
[Components that are unhealthy on every `scobasic` install](#components-that-are-unhealthy-on-every-scobasic-install).

### External Secrets does not start after the installation

No ExternalSecret or PushSecret on the cluster has a status, and the
`stakater-external-secrets-operator` namespace runs the operator pod and
nothing else:

```bash
oc get externalsecrets.external-secrets.io -A
oc get pods -n stakater-external-secrets-operator
```

First check that the component `external-secrets-instance` is not in the state
described in
[An Application failed during the installation and stays that way](#an-application-failed-during-the-installation-and-stays-that-way).
If it is `Synced`, look at what the operator reports:

```bash
oc get operatorconfigs.operator.external-secrets.io eso-instance \
  -n stakater-external-secrets-operator \
  -o jsonpath='{range .status.conditions[?(@.type=="ReleaseFailed")]}{.status} {.reason}: {.message}{"\n"}{end}'
```

This entry applies when it keeps printing:

```text
True InstallError: failed to install release: unable to build kubernetes objects from release manifest: Get "https://<address>/openapi/v2?timeout=32s": net/http: request canceled (Client.Timeout exceeded while awaiting headers)
```

The operator's first attempt ran in the first minutes of the installation,
while several hundred resource types were being created, and its request to the
Kubernetes API timed out. The operator reports that same failure at every
retry, also when the API answers quickly again. Waiting does not help.

Delete the operator pod. The new pod installs External Secrets at its first
attempt:

```bash
oc delete pod <external-secrets-operator-controller-manager-pod> \
  -n stakater-external-secrets-operator
```

About a minute later the `eso-instance` pods run and the ClusterSecretStore is
ready:

```bash
oc get pods -n stakater-external-secrets-operator
oc get clustersecretstores.external-secrets.io stakater-cluster-secret-store
```

This has happened on a new installation of `ksp-system` 0.0.56. 0.0.57,
0.0.60 and 0.0.61 install the same version of the External Secrets operator
(v0.11.0).

### `ksp up` stops at the first chart with a PushSecret that is not ready

`ksp up` installs its first chart, `crossplane`, waits until the timeout and
ends with:

```text
Error: resource PushSecret/crossplane-system/crossplane-registry-pull-secret not ready. status: InProgress, message: could not get ClusterSecretStore "stakater-cluster-secret-store", ClusterSecretStore.external-secrets.io "stakater-cluster-secret-store" not found
context deadline exceeded
```

This happens with `ksp` v2.14.1 and older on a cluster that already served the
External Secrets API before the installation. Check both:

```bash
ksp version
oc api-resources --api-group=external-secrets.io
```

When the cluster serves that API, the first charts of these `ksp` versions
create objects that need the platform's ClusterSecretStore. It only exists much
later in the installation, so the object above cannot become ready at this
point. `ksp` v2.14.2 and later do not create these objects during the
installation.

Do two things:

1. Settle what happens to the External Secrets operator that is already on the
   cluster. The platform installs its own. Contact us before you go on.
1. Install `ksp` v2.14.2 or later, see
   [KubeStack+ CLI](prerequisites.md#kubestack-cli-ksp), and run the same
   `ksp up` command again. It installs the failed chart again, this time
   without the object that was stuck. The table there shows
   which `ksp-system` version each `ksp` version installs.

Then check that the first chart is installed. `STATUS` must be `deployed`:

```bash
helm status crossplane -n crossplane-system
```

### Users and groups are created but never become Ready

On `ksp-system` 0.0.57 and older, organizations become Ready, but every `User`
and `Group` claim stays `READY False`. `IdentityProvider` claims, on releases
that have this API, are affected in the same way. On the cluster, the identity
resources behind those claims are not synced, and one object is missing:

```bash
oc get users.user.keycloak.m.crossplane.io,groups.group.keycloak.m.crossplane.io -A
oc get clusterproviderconfigs.keycloak.m.crossplane.io
```

The first command shows `SYNCED False` for every resource. The second finds
nothing. Each resource says which object it misses:

```bash
oc get users.user.keycloak.m.crossplane.io -A \
  -o jsonpath='{range .items[*]}{.metadata.name}: {.status.conditions[?(@.type=="Synced")].message}{"\n"}{end}'
```

Every line ends with:

```text
cannot get referenced ProviderConfig: ClusterProviderConfig.keycloak.m.crossplane.io "keycloak-config-rhbk-public" not found
```

Users, groups and identity providers are created through a connection object
that these releases do not install. Organizations use an older object for the
same connection, which is installed, so they keep working.

`ksp-system` 0.0.60 and later install the object. Upgrade, see
[Upgrading the platform](#upgrading-the-platform).

If you cannot upgrade yet, create the object yourself. First check that the
Secret it points at exists:

```bash
oc get secret keycloak-config-rhbk-public -n crossplane-system
```

Then apply:

```yaml
apiVersion: keycloak.m.crossplane.io/v1beta1
kind: ClusterProviderConfig
metadata:
  name: keycloak-config-rhbk-public
spec:
  credentials:
    source: Secret
    secretRef:
      key: credentials
      name: keycloak-config-rhbk-public
      namespace: crossplane-system
```

It has the same name and content as the object that 0.0.60 installs. Within a
few minutes the resources show `SYNCED True` and `READY True`, and the claims
become Ready:

```bash
oc get users.user.keycloak.m.crossplane.io,groups.group.keycloak.m.crossplane.io -A
```

### A hosted cluster's control plane does not roll out while a node is unavailable

A new hosted cluster does not get past its first control plane pods, or an
existing one does not finish a change to its control plane, such as a new
version or a new certificate. Check the nodes of the hosting cluster first:

```bash
oc get nodes
```

Look for a node that is `NotReady` or `SchedulingDisabled`. Then look at the
control plane of the hosted cluster, which runs in the namespace
`hypershift-<name>-<name>`:

```bash
oc get pods -n hypershift-<name>-<name> --field-selector=status.phase=Pending
oc get controlplanecomponents.hypershift.openshift.io -n hypershift-<name>-<name> \
  -o jsonpath='{range .items[*]}{.metadata.name}: {.status.conditions[?(@.type=="RolloutComplete")].status} {.status.conditions[?(@.type=="RolloutComplete")].message}{"\n"}{end}'
```

In this case a pod of a component that runs three copies, such as `etcd` or
`kube-apiserver`, is `Pending`, and that component reports `False`. The
components that need it report `False` too, with
`Waiting for Dependencies: kube-apiserver` or `Waiting for Dependencies: etcd`.

With the `HighlyAvailable` policy, which is the default, a hosted control plane
runs three copies of its datastore and three of its API server, and two copies
of the same component never share a node. With fewer than three nodes that can
take these pods, the third copy cannot be scheduled and the rollout does not
complete. Most other parts of the control plane are only created or updated
after the API server has completed its rollout, so they wait. This is how the
hosted control plane operator works. It does not depend on the `ksp-system`
release.

Make the node available again, for a cordoned node with:

```bash
oc adm uncordon <node>
```

Then the pending pod can be scheduled. Run the second command again until every
component reports `True`.

If the cluster cannot keep three such nodes, choose single-replica control
planes before you create hosted clusters. The setting is under
[If your storage is node-local](#if-your-storage-is-node-local). An existing
hosted cluster keeps its policy. It cannot be changed after the cluster is
created.

### A new hosted cluster never finishes installing and `ingress` stays Degraded

A new hosted cluster gets its nodes, and every cluster operator becomes healthy
except `ingress`, which stays `Degraded`. The cluster version never reports the
installation as completed. Inside the hosted cluster:

```bash
oc get clusteroperator ingress
oc get clusterversion
```

Compare the domain the cluster was given with the domain its default router
uses:

```bash
oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}{"\n"}'
oc get ingresscontrollers.operator.openshift.io default -n openshift-ingress-operator \
  -o jsonpath='{.status.domain}{"\n"}'
```

Both must print `apps.<cluster-name>.<base-domain>`. In this case the second
one prints `apps.<base-domain>`, without the cluster name.

The platform writes its settings for the default router soon after the hosted
cluster has created it. One of them is a domain without the cluster name. When
it arrives after the router has been admitted, the router ignores it. When it
arrives before, the router keeps that domain. Routes that carry their own host
name, such as the console, still work. Routes that take their host name from
the router's domain get a wrong one. The canary route that the `ingress`
operator checks is one of them, so the operator stays `Degraded`.

It is a matter of timing, and it can happen on every release up to
`ksp-system` 0.0.61. No release fixes it yet. The repair changes the router of
the hosted cluster, so contact us with the output of the two commands above.

## Upgrading the platform

`ksp up` installs the platform but does not upgrade it: on an installed cluster
it reports the cluster as complete and changes nothing. Upgrade the `ksp-system`
release with Helm instead. You need Helm v3.14 or later, logged in to the
registry with the same token you installed with.

Which version to upgrade to, which upgrades are tested, and what each one needs
before and after it are in the release notes, see
[Upgrading `scobasic` Between Versions](../release-notes/scobasic-upgrades.md).
Read that page first, then follow the steps below.

### Upgrade steps

1. Save the state before the upgrade, so that you can compare afterward:

    ```bash
    helm list -n ksp-system
    oc get configurations.pkg.crossplane.io | grep ksp-system
    oc get applications.argoproj.io -A | grep -v -E 'Synced\s+Healthy'
    oc get organizations.infrastructure.stakater.com -A
    ```

1. List your overrides. These are the `EnvironmentConfig` objects you created
   to change a component. The ones the platform creates are owned by the
   `KubeStackConfig` claim, and this command leaves them out:

    ```bash
    oc get environmentconfigs -l kubestack.stakater.com/config-scope=addon \
      -o custom-columns='NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].kind' \
      | grep -v KubeStackConfig
    ```

    If it prints only the header line, you have no overrides. An override
    stays in force across the upgrade. A component whose version or values an
    override sets keeps them, and does not follow the new version. For each
    object in the list, decide whether the new version still needs it. To
    remove an override, delete the object. To put it back, apply your file
    again.

1. Do what your upgrade needs beforehand, see
   [What each jump needs](../release-notes/scobasic-upgrades.md#what-each-jump-needs).

1. Check that you can read the version you upgrade to:

    ```bash
    helm show chart oci://ghcr.io/stakater/registry/charts/crossplane-package-ksp-system --version <version>
    ```

    If it answers `403` or `denied`, log in again with
    `helm registry login ghcr.io -u <github-user> --password-stdin`.

1. Upgrade:

    ```bash
    helm upgrade ksp-system oci://ghcr.io/stakater/registry/charts/crossplane-package-ksp-system \
      --version <version> -n ksp-system --reset-then-reuse-values
    ```

    Use `--reset-then-reuse-values`, not `--reuse-values`: the latter keeps the
    old package versions, so nothing changes.

    Check that Helm has the new version: `helm list -n ksp-system` shows
    `crossplane-package-ksp-system-<version>` with the status `deployed`.

    Treat the upgrade as one-way. Going back to an earlier version, with
    `helm rollback` or with a lower `--version`, is not tested.

1. After a few minutes, check the platform packages moved and are healthy, and
   let Argo CD settle:

    ```bash
    oc get configurations.pkg.crossplane.io | grep ksp-system
    oc get applications.argoproj.io -A | grep -v -E 'Synced\s+Healthy'
    ```

    The first command shows `kubestack-config` and `kubestack-plus` at the
    versions the release notes give for
    [your `ksp-system` version](../release-notes/scobasic-upgrades.md#which-version-to-upgrade-to),
    with `INSTALLED` and `HEALTHY` both `True`.
    The second command lists the Applications that are not `Synced` and
    `Healthy`. Compare that list with the one you saved before the upgrade,
    with
    [Components that are unhealthy on every `scobasic` install](#components-that-are-unhealthy-on-every-scobasic-install),
    and with what the release notes say your upgrade leaves behind.

1. Check the organizations:

    ```bash
    oc get organizations.infrastructure.stakater.com -A
    ```

    Every organization that showed `READY` `True` before the upgrade shows it
    again.

1. Do what your upgrade needs afterward, see
   [What each jump needs](../release-notes/scobasic-upgrades.md#what-each-jump-needs).

If a check does not give the result described here, do not delete Applications
or claims to retry, see
[Unhealthy Applications: do not delete them to retry](#unhealthy-applications-do-not-delete-them-to-retry).
Contact us with the output of the checks.

## What's Next?

- [Configuration](configuration.md) - Post-installation configuration
- [Choosing the Platform Secret Store Unseal Method](openbao-unseal.md)
