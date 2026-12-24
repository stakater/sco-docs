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
| OpenShift 4.19+ | 4.20 and 4.21 are tested. On versions other than 4.21 and 4.22, run `ksp up` with `--skip-openshift-version-check` — see [OpenShift version](prerequisites.md#openshift-version) |
| `cluster-admin` | the installation creates namespaces, custom resources, operators and role bindings |
| A working RWO StorageClass | **you provide this** |
| Working `LoadBalancer` Services | **you provide this** |
| Wildcard DNS for `*.<apps-domain>` | platform routes are templated from it |
| Wildcard DNS for `*.public.<base>` | **you create this after installing**. `<base>` is `<apps-domain>` without its leading `apps.`. The sign-in pages and the SCO console are served there. See [Certificates and DNS](#certificates-and-dns) |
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
    load. `*.public` does not mean the router faces the internet; see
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

These stay unhealthy on current releases. They are known issues on our side,
not something wrong with your cluster, and nothing else depends on them. Leave
them as they are; in particular, do not create the secrets they are missing.

| Component | What you see | Why |
|---|---|---|
| `crossplane-observability`, `openbao-observability` | `OutOfSync` / `Missing`, sync error "one or more synchronization tasks are not valid" | They include a monitoring dashboard whose type `scobasic` does not install. Fixed in an upcoming release, after which their alerts and scrape configuration apply. |
| `rh-openshift-gitops-instance` | `Degraded` on the ExternalSecrets `argocd-entra-oidc` and `keycloak-client-secret` | Sign-in through Stakater's own identity provider, which `scobasic` does not use. The Argo CD local admin login works. Fixed in an upcoming release. |
| `rhbk-config` | `Degraded` on `<cluster-name>-cluster-sso-oidc`, `<cluster-name>-realm-creds` and their PushSecrets | The first is the same sign-in path as above and is fixed in an upcoming release; `realm-creds` is still open. |
| `rh-group-sync-operator-config` | `Degraded` on the ExternalSecret `azure-group-sync` | Group sync from Microsoft Entra ID, which `scobasic` does not use. |
| `crossplane-provider-aws-config` | `Degraded` on `stakater-aws-config-es` | Only when you provide no AWS credentials. |

Because of these, `oc get kubestackplus` keeps reporting `READY False` with
"Unready resources" naming them. Check that the names it lists are only these.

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

| API | On `scobasic` | What it needs |
|---|---|---|
| `Organization`, `Project`, `User`, `Group` | Works | Nothing extra |
| `Mesh` | Works once the platform mesh is on | `meshPlatform.enabled: true` on the `KubeStackConfig` claim. It is off by default on `scobasic`. With `dns.type: byo`, also create its [DNS records](private-ca.md#records-for-the-platform-mesh) |
| `OpenShiftCluster` | Works | OpenShift Virtualization and the hosted control plane operator (multicluster engine) on the cluster. `scobasic` installs neither |
| `VirtualMachine` | Works | OpenShift Virtualization on the cluster. `scobasic` does not install it |
| `Postgres` | Works | See below |
| `S3Bucket` | Does not provision | OpenShift Data Foundation object storage. `scobasic` does not install it |
| `Vault`, `MeshRouter` | Not yet validated | — |

### `Postgres`

Current `scobasic` installs ship a working package. Older ones (before
`sco-package-database` `0.0.6`, which carries `postgres-database` `0.0.13`) accept the
claim and then silently provision nothing: an empty namespace with no database, no
credentials and no connection details. On an older install, check what the cluster
runs before filing a fault:

```bash
oc get configuration.pkg.crossplane.io package-postgres-database \
  -o jsonpath='{.spec.package}'
```

Two things to expect even on a working package:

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

## Upgrading the platform

`ksp up` installs the platform but does not upgrade it: on an installed cluster
it reports the cluster as complete and changes nothing. Upgrade the `ksp-system`
release with Helm instead. You need Helm v3.14 or later, logged in to the
registry with the same token you installed with.

Choose the release first, read what your jump needs, then follow the
[upgrade steps](#upgrade-steps).

### Which release to upgrade to

What you upgrade is the Helm chart `crossplane-package-ksp-system`. This page
calls a version of it a `ksp-system` release. Each release installs one fixed
pair of platform packages. See which release the cluster runs:

```bash
helm list -n ksp-system
```

The `CHART` column shows it, for example
`crossplane-package-ksp-system-0.0.57`.

| `ksp-system` | `kubestack-config` | `kubestack-plus` | Status |
|---|---|---|---|
| 0.0.61 | 0.9.26 | 0.1.6 | Supported. **Upgrade to this release** |
| 0.0.60 | 0.9.16 | 0.1.5 | Supported |
| 0.0.59 | 0.9.9 | 0.1.5 | **Not supported.** Do not install it, and do not upgrade to it |
| 0.0.58 | 0.9.7 | 0.1.5 | **Not supported.** Do not install it, and do not upgrade to it |
| 0.0.57 | 0.8.28 | 0.1.1 | Supported |
| 0.0.56 | 0.8.10 | 0.1.1 | Supported |
| 0.0.55 | 0.8.5 | 0.1.1 | Supported |
| 0.0.53 | 0.7.5 | 0.0.73 | Supported |
| 0.0.49 | 0.4.34 | 0.0.70 | Supported |
| 0.0.45 | 0.4.6 | 0.0.68 | Supported |
| 0.0.43 | 0.3.44 | 0.0.65 | Supported |
| 0.0.40 | 0.3.15 | 0.0.59 | Supported |
| 0.0.39 | 0.3.8 | 0.0.59 | Supported |

Three things to know about this table:

- **0.0.58 and 0.0.59 are not supported.** On a cluster whose `KubeStackConfig`
  claim has `aws.enabled: false`, they make every organization that has its
  own Vault not ready. If the cluster already runs one of them, see
  [If the cluster already runs 0.0.58 or 0.0.59](#if-the-cluster-already-runs-0058-or-0059).
- **A version is not supported only because the registry has it.** The
  registry also holds versions that are not in this table. Do not install a
  version, and do not upgrade to it, unless it is listed as supported.
- **A supported release can have a gap that a later release closes**, so do
  not stop below 0.0.60:
    - On 0.0.53 and earlier, a new organization with default settings does
      not become ready, because a chart it installs cannot be pulled. See
      [Images or charts cannot be pulled](#images-or-charts-cannot-be-pulled).
    - On 0.0.56 and 0.0.57, the Vault of an organization cannot unseal on a
      cluster where `openbao.<apps-domain>` resolves to a public address. The
      organization then stays not ready. 0.0.60 closes this gap.

The list of supported releases is the file `supported.yaml` in the GitHub
repository `stakater/registry`. The GitHub account that has registry access can
read that repository. Sign in to GitHub with it and open
`https://github.com/stakater/registry/blob/main/supported.yaml`:

- `combinations` lists the supported versions, each as `kspSystemChart`.
  Upgrade to the highest one.
- `unsupported` lists versions that are in the registry and must not be
  installed, each with the reason.

If that file and the table above differ, the file is right.

### Tested jumps

An upgrade is tested as a jump from one release to another. These jumps were
tested in place, on `scobasic` clusters that install from the distribution
registry:

| From | To | Read first |
|---|---|---|
| 0.0.53 | 0.0.56 | [From 0.0.53 to 0.0.56](#from-0053-to-0056) |
| 0.0.56 | 0.0.57 | [From 0.0.56 to 0.0.57](#from-0056-to-0057) |
| 0.0.57 | 0.0.60 | [From 0.0.57 to 0.0.60](#from-0057-to-0060) |
| 0.0.59 | 0.0.60 | [If the cluster already runs 0.0.58 or 0.0.59](#if-the-cluster-already-runs-0058-or-0059) |
| 0.0.60 | 0.0.61 | [From 0.0.60 to 0.0.61](#from-0060-to-0061) |

To cross several releases, take these jumps one after the other, and check the
result after each one. For a jump that is not in the table, for example from
0.0.55, or from 0.0.49 or earlier, contact us before you upgrade.

The test clusters had `aws.enabled: false` in the `KubeStackConfig` claim and
the platform mesh off. Organization meshes were not part of the tests.

### Upgrade steps

1. If the claim has `dns.type: byo`, check that it names the domain for hosted
   OpenShift clusters. From `ksp-system` 0.0.53 on the platform requires it:

    ```bash
    oc get kubestackconfig -A -o custom-columns='NAME:.metadata.name,DNS:.spec.parameters.dns.type,HOSTED-CLUSTER-DOMAIN:.spec.parameters.openshiftCluster.internal.baseDomain'
    ```

    If `DNS` is `byo` and `HOSTED-CLUSTER-DOMAIN` is `<none>`, add
    `openshiftCluster.internal.baseDomain` to the claim before you upgrade, see
    [Certificates and DNS](#certificates-and-dns). Otherwise, the platform stops
    applying the claim after the upgrade, see
    [Troubleshooting](#the-claim-reports-dnstype-is-byo).

1. If the cluster runs a release below 0.0.57, read the
   [Breaking Changes of Release 1.3.0](../release-notes/1.3.0.md#breaking-changes)
   and do what they list under "Before you upgrade". `ksp-system` 0.0.57
   carries the `kubestack-config` of that release, 0.8.28, and `kubestack-plus`
   0.1.1. 0.0.55 and 0.0.56 carry earlier versions that already hold part of
   its changes.

1. Save the state before the upgrade, so that you can compare afterwards:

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
    override sets keeps them, and does not follow the new release. For each
    object in the list, decide whether the new release still needs it. To
    remove an override, delete the object. To put it back, apply your file
    again.

1. Do what your jump needs before the upgrade, see
   [What each jump needs](#what-each-jump-needs).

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

    Treat the upgrade as one-way. Going back to an earlier release, with
    `helm rollback` or with a lower `--version`, is not tested.

1. After a few minutes, check the platform packages moved and are healthy, and
   let Argo CD settle:

    ```bash
    oc get configurations.pkg.crossplane.io | grep ksp-system
    oc get applications.argoproj.io -A | grep -v -E 'Synced\s+Healthy'
    ```

    The first command shows `kubestack-config` and `kubestack-plus` at the
    versions of the table above, with `INSTALLED` and `HEALTHY` both `True`.
    The second command lists the Applications that are not `Synced` and
    `Healthy`. Compare that list with the one you saved before the upgrade,
    with
    [Components that are unhealthy on every `scobasic` install](#components-that-are-unhealthy-on-every-scobasic-install),
    and with what your jump leaves behind.

1. Check the organizations:

    ```bash
    oc get organizations.infrastructure.stakater.com -A
    ```

    Every organization that showed `READY` `True` before the upgrade shows it
    again.

1. Do what your jump needs after the upgrade, see
   [What each jump needs](#what-each-jump-needs).

If a check does not give the result described here, do not delete Applications
or claims to retry, see
[Unhealthy Applications: do not delete them to retry](#unhealthy-applications-do-not-delete-them-to-retry).
Contact us with the output of the checks.

### What each jump needs

#### From 0.0.53 to 0.0.56

Before the upgrade, check that one node has 1 CPU that no pod has requested:

```bash
oc describe nodes | grep -A 5 'Allocated resources'
```

The `cpu` line shows how much of each node is requested. The upgrade replaces
the pod of the console gateway, and starts the new pod before it stops the old
one. The new pod requests 1 CPU.

After the upgrade, look at the gateway:

```bash
oc get pods -n cloud-orchestrator-gateway
```

If no node has 1 CPU free, the new pod stays `Pending`, `oc describe pod`
reports `Insufficient cpu` for it, and the Application
`cloud-orchestrator-portal` shows `Degraded`. The old pod keeps serving the
console. Free 1 CPU on one node, or add a node. The new pod then starts by
itself, and the Application turns `Healthy`.

#### From 0.0.56 to 0.0.57

After the upgrade, the Application `multi-tenant-operator-config` stays
`OutOfSync`. Its health is `Healthy`. List what it waits for (use the
namespace of your own Argo CD if the platform uses that one):

```bash
oc get applications.argoproj.io multi-tenant-operator-config -n openshift-gitops \
  -o jsonpath='{range .status.resources[?(@.requiresPruning==true)]}{.kind}/{.name}{"\n"}{end}'
```

It prints `Tenant/alpha`, `Tenant/constellation`, `Extensions/alpha` and
`Extensions/constellation`. From 0.0.57 on, the platform no longer creates
these default team Tenants and their Extensions. On this jump Argo CD does not
delete them, because they still carry the annotation
`argocd.argoproj.io/sync-options: Prune=false,Delete=false`. So the four
objects stay on the cluster.

This is expected on this jump, and it stays that way through later upgrades.
An organization uses the Tenant that has its name. Do not delete `alpha` or
`constellation` while an organization of that name exists. Contact us if you
want the four objects removed.

#### From 0.0.57 to 0.0.60

Before the upgrade, protect the Postgres backup package. Run this directly
before the `helm upgrade` command:

```bash
oc annotate configurations.pkg.crossplane.io package-postgres-backup \
  argocd.argoproj.io/sync-options=Prune=false,Delete=false
oc get configurations.pkg.crossplane.io package-postgres-backup \
  -o jsonpath='{.metadata.uid}{" "}{.metadata.annotations.argocd\.argoproj\.io/sync-options}{"\n"}'
```

The second command prints the UID of the package and
`Prune=false,Delete=false`. Keep the UID.

0.0.60 moves this package to an Application of its own. Without the
annotation, the jump deletes the Configuration `package-postgres-backup` with
its definition and installs both again. Every Postgres backup object
(`xpostgresbackups.infrastructure.stakater.com`) on the cluster is deleted
with the definition. With the annotation, Argo CD leaves the package in place
during the move.

You do not remove the annotation afterwards: from 0.0.60 on, the platform sets
it itself. If you decide not to upgrade, remove it with
`oc annotate configurations.pkg.crossplane.io package-postgres-backup argocd.argoproj.io/sync-options-`.

After the upgrade:

- Run the second command again. It prints the same UID as before.
- The Application `crossplane-package-postgres-backup` is new, and the
  Application `operator-catalogs` is gone. Both belong to the release.
- The claim accepts `certificate.patchDefaultIngress` and
  `certificate.patchApiServer`, see
  [Keeping the default router and API server certificates](#keeping-the-default-router-and-api-server-certificates).
- With `aws.enabled: false`, each organization Vault has one object that
  shows `SYNCED` `False`, and its nightly snapshot job fails:

    ```bash
    oc get xawsbackupbuckets.infrastructure.stakater.com
    ```

    The objects are named `<organization>-bao-backups`. The platform prepares
    a backup of the Vault to AWS also on a cluster without AWS. The
    organization and its Vault are ready all the same. This is not new in
    0.0.60, and there is nothing to do.

#### From 0.0.60 to 0.0.61

This jump needs no extra step before the upgrade.

During the upgrade, an organization can show `READY` `False` for about a
minute while its packages change. Its Vault pods are not restarted by the
upgrade.

After the upgrade:

- No Application is new, and none is gone.
- A cluster that runs the community External Secrets operator keeps it, at the
  same version.

### If the cluster already runs 0.0.58 or 0.0.59

Move the cluster to 0.0.60 first, then to 0.0.61 as a jump of its own. What
you do first depends on the `aws.enabled` setting of the `KubeStackConfig`
claim:

```bash
oc get kubestackconfig -A -o custom-columns='NAME:.metadata.name,AWS:.spec.parameters.aws.enabled'
```

- `AWS` shows `true` or `<none>`: follow the [upgrade steps](#upgrade-steps).
- `AWS` shows `false`: repair the cluster as described below, then upgrade.

With `aws.enabled: false`, these two releases remove a part of the platform
that the Vault of every organization needs. You see two things:

```bash
oc get organizations.infrastructure.stakater.com -A
oc get applications.argoproj.io -A | grep crossplane-package-aws-backup-bucket
```

- Organizations that have their own Vault show `READY` `False`. They turned
  not ready within minutes of the upgrade to 0.0.58 or 0.0.59. Their Vault
  pods keep running.
- The Application `crossplane-package-aws-backup-bucket` shows `OutOfSync` and
  `Progressing`. It is being deleted, and the deletion never finishes.

Repair in this order. The order was tested on a cluster that ran 0.0.59.

1. List the objects that hold up the deletion:

    ```bash
    oc get xawsbackupbuckets.infrastructure.stakater.com
    ```

    There is one for each organization Vault, named
    `<organization>-bao-backups`. If the command lists nothing, or answers
    that the resource type does not exist, skip the next step.

1. Release each object:

    ```bash
    oc patch xawsbackupbuckets.infrastructure.stakater.com <name> --type=merge -p '{"metadata":{"finalizers":null}}'
    ```

    **Do this only on a cluster that never had AWS switched on.** There the
    objects stand for nothing. On a cluster that once had AWS credentials they
    can stand for real buckets and users, and this step leaves those behind
    in AWS: contact us instead.

    This step cannot be undone: the objects are deleted. 0.0.60 creates them
    again.

    Within a minute the objects and the Application are gone, and this prints
    nothing:

    ```bash
    oc get applications.argoproj.io -A | grep crossplane-package-aws-backup-bucket
    ```

    The organizations stay not ready until the upgrade.

1. Upgrade to 0.0.60 with the [upgrade steps](#upgrade-steps). You do not need
   the step for `package-postgres-backup`: on 0.0.58 and 0.0.59 the package
   already has the annotation.

1. Check the result. Within about five minutes the Application
   `crossplane-package-aws-backup-bucket` is back, `Synced` and `Healthy`, and
   every organization shows `READY` `True`:

    ```bash
    oc get applications.argoproj.io -A | grep crossplane-package-aws-backup-bucket
    oc get organizations.infrastructure.stakater.com -A
    ```

    The objects from the first step are back too, with `SYNCED` `False`. That
    is expected on a cluster without AWS, see
    [From 0.0.57 to 0.0.60](#from-0057-to-0060).

When the checks pass, continue with
[From 0.0.60 to 0.0.61](#from-0060-to-0061).

If the cluster had Postgres backups set up before it moved to 0.0.58 or
0.0.59, check that they exist. The jump into these releases deleted the
Postgres backup package and installed it again, as described under
[From 0.0.57 to 0.0.60](#from-0057-to-0060):

```bash
oc get xpostgresbackups.infrastructure.stakater.com -A
```

If the list is not what you expect, contact us.

## What's Next?

- [Configuration](configuration.md) - Post-installation configuration
- [Choosing the Platform Secret Store Unseal Method](openbao-unseal.md)
