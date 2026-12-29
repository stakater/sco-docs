# Prerequisites

Requirements for installing Stakater Cloud Orchestrator on OpenShift.

## Cluster Requirements

- **Platform**: Red Hat OpenShift — **4.19+** for `scobasic`, **4.21 or 4.22** for `hosting` (`ocp` is the only currently supported platform). See [OpenShift version](#openshift-version)
- **Deployment**: Bare metal (production-supported)
- **Access**: Cluster administrator privileges
- **Nodes**: Minimum 6 worker nodes recommended for production
- **Storage**: Depends on the variant — see [Which variant are you installing?](#which-variant-are-you-installing) below

### OpenShift version

| Variant | OpenShift | Why |
|---|---|---|
| `hosting` | **4.21 or 4.22** | It installs ODF and OpenShift Virtualization, whose versions are pinned per OpenShift minor |
| `scobasic` | **4.19+** (4.20 and 4.21 are tested) | It installs neither, so it does not depend on those pins |

Check the version your cluster runs with:

```bash
oc get clusterversion version -o jsonpath='{.status.desired.version}{"\n"}'
```

Before it applies the claims, `ksp up` compares the cluster's OpenShift minor
with the minors the platform release declares support for (4.21 and 4.22). What
happens on another minor depends on the variant:

- **`hosting`**: `ksp up` stops with an `OpenShift Version Mismatch` error.
- **`scobasic`**: `ksp` v2.8.5 and later print a warning and continue, because
  this variant installs neither ODF nor OpenShift Virtualization. v2.7.1 to
  v2.8.4 stop here as well: with those versions, add
  `--skip-openshift-version-check` to `ksp up`.

### Which variant are you installing?

If you install SCO yourself, you are installing **`scobasic`**: it is the variant the distribution registry carries. **`hosting`** is installed by Stakater on Stakater-managed hubs and is not available from the distribution registry.

The two variants make **opposite assumptions about storage and load balancing**, and getting this backwards is the most common cause of a failed installation.

| | `hosting` | `scobasic` |
|---|---|---|
| Intended for | A Stakater-managed hub: a cluster dedicated to SCO, installed from scratch by Stakater | An existing cluster of yours, which SCO joins |
| Storage | **SCO installs it** (ODF). Provide worker nodes with unused raw disks. | **You provide it.** SCO installs no storage layer — an RWO StorageClass must already work. |
| Load balancing | Provided by the platform layer SCO installs | **You provide it.** On bare metal, install and configure MetalLB *before* installing SCO. |
| Cluster management, Hypershift | Installed | Not installed |

!!! warning "`scobasic` does not install storage or load balancing"
    If you are installing `scobasic`, the requirements below that describe SCO
    deploying ODF do **not** apply to you. Your cluster must already provide a
    working RWO StorageClass and working `LoadBalancer` Services. See
    [`scobasic` Installation](scobasic.md) for the full requirements.

### Compute Resources

Recommended minimum capacity for the SCO platform on the **`hosting`** variant
(for `scobasic`, see [its own sizing](scobasic.md#capacity) — it is
considerably smaller):

| Role | Count | vCPU | RAM |
|------|-------|------|-----|
| Control plane nodes | 3 | 8 | 32 GB (48 GB recommended) |
| Worker nodes | 6+ | 16 | 64 GB |

Storage: 500 GB+ available across workers.

The control plane nodes need more than Red Hat's minimum of 4 vCPU and 16 GB,
because SCO adds load to the API server. See
[Control-plane nodes](footprint.md#control-plane-nodes).

### What the `hosting` variant installs

This section describes Stakater-managed hubs. For your own cluster, see [`scobasic` Installation](scobasic.md).

`hosting` is the **full greenfield deployment**. Starting from a base OpenShift cluster, `ksp up` brings up the **entire stack** — these components are **not** pre-installed:

- **Platform foundation** — GitOps (OpenShift GitOps / Argo CD), Crossplane (operator, providers, functions), storage (ODF), cluster management (ACM), Hypershift, and the supporting identity and secrets services.
- **SCO layer** — the Stakater Cloud control plane and all the user-facing cloud APIs (`*.cloud.stakater.com`) your tenants consume.

The only things provided up front are a base cluster with enough capacity (see above), wildcard DNS/TLS, and the `ksp` CLI plus registry credentials. `ksp up` installs and wires everything else.

## Tool Requirements

### KubeStack+ CLI (`ksp`)

The `ksp` CLI is publicly downloadable. Builds are available for **Linux x86_64**,
**Linux arm64** (from v2.14.0), **macOS arm64** (Apple Silicon), and **Windows x86_64**.

Each `ksp` release installs one specific platform release, and only some of those are
available from the customer distribution registry, so use a supported version. A
platform release is a version of the `ksp-system` chart. The other installation pages
name releases by that number, for example "`ksp-system` 0.0.60 or later".

| `ksp` version | Installs `ksp-system` | Customer install |
|---|---|---|
| **v3.0.3** (recommended) | 0.0.61 | Supported for the brownfield (`scobasic`) variant. Installs the newest supported platform release. The distribution registry is the default, so the registry-secret file needs no `profile` line. `ksp up` also stops before it changes anything when the claim's `variant` or a registry address in your files does not fit that registry. See [Prepare Registry Credentials](openshift.md#step-3-prepare-registry-credentials) |
| v3.0.0 – v3.0.2 | 0.0.60 | Supported for the brownfield (`scobasic`) variant, but not recommended for new installs: they install an older platform release. Like v3.0.3, they use the distribution registry by default and check your files against it before they change anything |
| v2.14.1 – v2.14.3 | 0.0.60 | Supported for the brownfield (`scobasic`) variant, but not recommended for new installs: they install an older platform release, the same as v3.0.0 – v3.0.2. The registry-secret file needs the `profile: distribution` line |
| v2.14.0 | 0.0.57 | Supported for the brownfield (`scobasic`) variant, but not recommended for new installs: it installs an older platform release. First version with a Linux arm64 build |
| v2.13.0 | 0.0.57 | Supported for the brownfield (`scobasic`) variant, but not recommended for new installs: it installs an older platform release. First version that passes the OpenShift cluster-wide proxy to the platform, see [Installing Behind an HTTP Proxy](http-proxy.md) |
| v2.12.1 | 0.0.57 | Supported for the brownfield (`scobasic`) variant. Installs the same platform release as v2.13.0, but does not pass a cluster-wide proxy to the platform |
| v2.9.0 – v2.12.0 | 0.0.53 (v2.9.0 – v2.9.8), 0.0.55 (v2.9.9), 0.0.56 (v2.9.10 – v2.12.0) | Supported for the brownfield (`scobasic`) variant, but not recommended for new installs: they install older platform releases. v2.9.0 or later is needed for a [private CA with certificate files](private-ca.md#option-2-certificate-files). See [Older v2.9 releases](#older-v29-releases) |
| v2.8.0 – v2.8.13, v2.7.1 | 0.0.43 (v2.7.1 – v2.8.2), 0.0.45 (v2.8.3 – v2.8.7), 0.0.49 (v2.8.8 – v2.8.13) | Supported for the brownfield (`scobasic`) variant, but not recommended for new installs. See [Older v2.8 releases](#older-v28-releases) |
| v2.6.0, v2.7.0 | 0.0.42 | **Not supported** — the platform release they install is not in the distribution registry, and `ksp up` fails partway through |
| v2.5.0 and earlier | 0.0.40 or older | Install an older platform release. Use the recommended version for new installs |

A newer `ksp` is not automatically supported: check this table, or ask Stakater, before
you upgrade the CLI.

`ksp update` only replaces the `ksp` binary on your machine with a release you
choose. It does not upgrade the platform on a cluster: for that, see
[Upgrading the platform](scobasic.md#upgrading-the-platform).

To see which platform release a cluster runs, list the `ksp-system` Helm release.
The `CHART` column shows `crossplane-package-ksp-system-<version>`:

```bash
helm list -n ksp-system
```

#### Older v2.9 releases

These releases still install a supported platform release, but on two of those
platform releases a new organization does not become ready. `ksp-system` 0.0.56
and later have neither problem:

- **v2.9.0 – v2.9.8** install `ksp-system` 0.0.53. The organization stays
  `READY False` because a chart pull fails with `403`. See
  [Verify the Organization](../service-provider-guide/organizations/creating-organizations.md#step-2-verify-the-organization).
- **v2.9.9** installs `ksp-system` 0.0.55. An organization becomes ready only
  with `bao.enabled: false`, that is, without a Vault of its own.

If an existing installation runs one of these, upgrade the platform. See
[Upgrading the platform](scobasic.md#upgrading-the-platform).

#### Older v2.8 releases

These releases still install a supported platform release, but two problems
are fixed only in later versions:

- **v2.8.0 – v2.8.11** start Argo CD's application controller with a 4 GiB
  memory limit. On a cluster that already runs many workloads, the controller
  can run out of memory before the platform raises the limit. It then restarts
  repeatedly, and nothing is synced.
- **v2.8.8 – v2.8.13** install a platform release that ships Crossplane v2.4.1.
  An upstream bug in that version
  ([crossplane/crossplane#7838](https://github.com/crossplane/crossplane/issues/7838))
  can stop some providers from starting after an upgrade, with a
  `ServiceAccount ... metadata.ownerReferences: Invalid value` error.

If an existing installation shows either symptom, contact Stakater.

Set `KSP_VERSION` to the recommended version from the table, then download the archive
for your platform, verify it, and put `ksp` on your `PATH`:

```bash
KSP_VERSION=<recommended version from the table>   # for example v3.0.3
BASE=https://kubestackspluscli.blob.core.windows.net/releases/$KSP_VERSION
curl -fLO "$BASE/kubestackplus-cli_${KSP_VERSION#v}_checksums.txt"

# Linux (x86_64)
curl -fLO "$BASE/ksp_linux_x86_64.tar.gz"
sha256sum --ignore-missing -c "kubestackplus-cli_${KSP_VERSION#v}_checksums.txt"
tar -xzf ksp_linux_x86_64.tar.gz
sudo mv bin/linux_amd64/ksp /usr/local/bin/ksp

# Linux (arm64), v2.14.0 or later
curl -fLO "$BASE/ksp_linux_arm64.tar.gz"
sha256sum --ignore-missing -c "kubestackplus-cli_${KSP_VERSION#v}_checksums.txt"
tar -xzf ksp_linux_arm64.tar.gz
sudo mv bin/linux_arm64/ksp /usr/local/bin/ksp

# macOS (Apple Silicon)
curl -fLO "$BASE/ksp_darwin_arm64.tar.gz"
shasum -a 256 --ignore-missing -c "kubestackplus-cli_${KSP_VERSION#v}_checksums.txt"
tar -xzf ksp_darwin_arm64.tar.gz
sudo mv bin/darwin_arm64/ksp /usr/local/bin/ksp
xattr -d com.apple.quarantine /usr/local/bin/ksp   # clear the Gatekeeper quarantine flag

# Verify
ksp version
```

On Windows, download `$BASE/ksp_windows_x86_64.zip`, extract it, and add the
`bin\windows_amd64` folder containing `ksp.exe` to your `PATH`.

The Linux x86_64 binary is also published as a container image,
`ghcr.io/stakater/kubestackplus-cli:<version>`, with `ksp` at `/usr/local/bin/ksp`.
The image holds `ksp` only, not the tools below.

### oc / kubectl

```bash
# Verify oc is installed and authenticated
oc version
oc whoami
```

`ksp up` calls `kubectl`, not `oc`, so `kubectl` must be on your `PATH` as well:

```bash
kubectl version --client
```

### Helm

`ksp up` runs `helm` on your machine to install the first charts, and you use
it again to [upgrade the platform](scobasic.md#upgrading-the-platform). Install
Helm 3, version 3.18 or later:

```bash
helm version --short
```

From v2.10.0, `ksp up` checks the Helm version before it changes anything and
stops on an older one, because older versions cannot pull the platform's
charts. See [Pre-flight checks](openshift.md#pre-flight-checks).

## Network Requirements

- **DNS**: Wildcard DNS configured for cluster ingress (e.g., `*.apps.cluster.example.com`)
- **TLS**: A way to issue certificates for your apps domain, including a wildcard: ACME with DNS-01 access to your DNS provider, or your own CA. You create a cert-manager `ClusterIssuer` from it after `ksp up` has run — see [Certificates and DNS](scobasic.md#certificates-and-dns). SCO installs cert-manager itself, so do not install it on the cluster yourself. With a private CA that only hands out certificates, you install one certificate as files instead — see [Private Certificate Authority](private-ca.md)
- **Connectivity**: Outbound access to container registries (docker.io, Quay.io, ghcr.io)
- **HTTP proxy**: If the cluster reaches the internet through a proxy, configure OpenShift's cluster-wide proxy before you run `ksp up`. See [Installing Behind an HTTP Proxy](http-proxy.md) for what `ksp up` sets and the destinations the proxy must allow

## Operators SCO Installs

SCO installs and manages its own operators, so none of them may already be on the cluster when you run `ksp up`:

- Crossplane
- cert-manager, including Red Hat's cert-manager Operator
- External Secrets, including the External Secrets Operator for Red Hat OpenShift
- Red Hat build of Keycloak
- CloudNativePG
- OpenShift Logging and the Cluster Observability Operator
- Vertical Pod Autoscaler
- kcp operator and etcd-druid
- `stunner`, the mesh TURN gateway
- OpenShift API for Data Protection (OADP), which includes Velero
- Multi Tenant Operator, Template Operator, cert-utils, and the patch, group sync, RBAC permissions and volume expander operators

The exception is OpenShift GitOps: `ksp up --brownfield` detects an existing installation and uses it.

A second copy of any other operator fights the copy SCO installs over the same cluster-wide resources. The installation then never finishes cleanly, and the platform's applications never become healthy. Leaving the component out of the platform doesn't work either, because other platform components depend on it.

Check before you install. Look for any of the operators above:

```bash
oc get csv -A -o custom-columns=NAME:.metadata.name --no-headers | sort -u
helm list -A
```

If one is installed and nothing on the cluster uses it yet, remove it before you run `ksp up`. If something already uses it, contact Stakater before you install.

If you keep your own External Secrets Operator for Red Hat OpenShift, as agreed with Stakater, allow its core controller to reach the organization Vaults on TCP port 8200. The operator blocks all traffic from its controller in the `external-secrets` namespace unless its `ExternalSecretsConfig` allows it, and an organization's secret store can't log in to its Vault without this port. Add this entry to the list and keep the entries you already have; the operator rejects removing or renaming an entry once it is applied:

```yaml
spec:
  controllerConfig:
    networkPolicies:
      - name: allow-egress-to-openbao
        componentName: ExternalSecretsCoreController
        egress:
          - ports:
              - protocol: TCP
                port: 8200
```

Support for using an operator you already run, instead of SCO installing its own, is planned.

## Registry Access

SCO platform components — packages, functions, Helm charts, and container images — are published to **Stakater's customer distribution registry** (`ghcr.io/stakater/registry`). It carries only released versions blessed for customer use. Installing SCO therefore **requires Stakater registry credentials**.

Access is tied to a GitHub account. You log in with your **own** GitHub username and a token you create yourself — Stakater does not issue a shared username or password.

1. Email `sales@stakater.com` (or your Stakater contact) to request access, and include the **GitHub username** that will pull the platform.
1. Accept the GitHub invitation you receive. Pull access starts once it is accepted.
1. On that GitHub account, create a **classic** personal access token with only the `read:packages` scope (**Settings → Developer settings → Personal access tokens → Tokens (classic)**). Fine-grained tokens do not work for this registry.
1. Check that it works before you install:

    ```bash
    echo "$TOKEN" | helm registry login ghcr.io -u <your-github-username> --password-stdin
    helm pull oci://ghcr.io/stakater/registry/charts/crossplane-package-ksp-system --version <version>
    ```

You supply the username and token to `ksp up` through a registry-secret file with `profile: distribution` set (`--registry-secret`) — see [OpenShift Installation](openshift.md). The token is yours: rotate or revoke it on GitHub whenever you need to.

The cluster also needs outbound connectivity to the public registries SCO depends on: docker.io, Quay.io, ghcr.io, and the Red Hat registry (for OpenShift platform components).

## Configuration Claim Files

Before running `ksp up` you need two claim files prepared:

1. **`KubeStackConfig`** — Platform configuration (name, location, domain)
1. **`KubeStackPlus`** — SCO platform deployment (variant, platform)

See [OpenShift Installation](openshift.md) for example claim files.

## Pre-Installation Checklist

- [ ] OpenShift cluster on bare metal at a [supported version](#openshift-version) for your variant
- [ ] Cluster administrator access
- [ ] `ksp` CLI installed and on PATH
- [ ] `kubectl` and [Helm](#helm) 3.18 or later installed and on PATH
- [ ] `oc` authenticated to the cluster
- [ ] Wildcard DNS configured
- [ ] ACME DNS-01 credentials or a CA key pair ready for the certificate issuer (`ClusterIssuer`) you create after installing, or, with a private CA, the [certificate installed as files](private-ca.md#option-2-certificate-files)
- [ ] None of the [operators SCO installs](#operators-sco-installs) already on the cluster, apart from OpenShift GitOps
- [ ] Registry access granted to your GitHub account, and a `read:packages` token created
- [ ] `KubeStackConfig` claim file prepared
- [ ] `KubeStackPlus` claim file prepared
- [ ] Minimum compute and storage capacity available
- [ ] For `scobasic`: a default StorageClass on the cluster, see [Storage](scobasic.md#storage)

## What's Next?

- [OpenShift Installation](openshift.md) - Run `ksp up` to install SCO
