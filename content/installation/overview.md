# Installation Overview

Learn how to install Stakater Cloud Orchestrator on your OpenShift cluster.

## Installation Method

SCO is installed using the **`ksp up`** command from the KubeStack+ CLI. Running `ksp up` locally, against the cluster your `oc`/`kubectl` context points at, bootstraps your OpenShift cluster with all required components.

!!! note "Get the CLI and credentials first"
    Request access from `sales@stakater.com` with the GitHub username that will pull the platform. Stakater grants that account access to the distribution registry. The `ksp` CLI is a public download. Complete the [Prerequisites](prerequisites.md) before you begin.

!!! info "Which variant?"
    Install the **`scobasic`** variant. It adds SCO to an OpenShift cluster you already run and expects that cluster to provide storage and load balancing — see [`scobasic` Installation](scobasic.md). It is the variant the distribution registry carries, so it is the one your credentials can install.

The **`hosting`** variant is the full deployment that also brings up the platform foundation (storage, GitOps, Hypershift, cluster management, …) on a base OpenShift cluster. Stakater installs it on Stakater-managed hubs. It is not available from the distribution registry, so you do not install it yourself.

The command takes two claim files plus your registry secret:

- **`-c`** — the `KubeStackConfig` claim, applied first to generate environment configuration
- **`-f`** — the `KubeStackPlus` claim, applied second to deploy the SCO platform
- **`--registry-secret`** — credentials for pulling SCO components from Stakater's private registry

```bash
ksp up -c kubestack-config-claim.yaml -f kubestack-plus-claim.yaml --registry-secret registry-secret.yaml
```

## Installation Flow

The `ksp up` command:

1. **Validates Prerequisites** — Checks for required cluster capabilities (Crossplane, providers, functions, Argo CD)
1. **Installs Core Components** — Deploys the composition framework and required operators
1. **Applies Config Claim** — Installs the `KubeStackConfig` claim to configure the environment
1. **Deploys SCO Platform** — Installs the `KubeStackPlus` claim to bring up the SCO platform
1. **Verifies Installation** — Ensures all components are healthy and ready

## Cluster Classification

When you run `ksp up`, the command classifies your cluster and determines the appropriate action:

| Classification | Description | Behaviour |
|----------------|-------------|-----------|
| **Greenfield** | No SCO components present | Full installation from scratch |
| **Valid Brownfield** | All components present | Continues from the current state |
| **Partial Brownfield** | Some components present | Blocked — reports what is missing |

## Supported Platform

SCO is installed and supported on **Red Hat OpenShift** on bare metal: **4.19+** for `scobasic`, **4.21 or 4.22** for `hosting`. See [OpenShift version](prerequisites.md#openshift-version).

## What's Next?

- [Prerequisites](prerequisites.md) - Check installation requirements
- [`scobasic` Installation](scobasic.md) - Step-by-step guide for installing on your own cluster
- [OpenShift Installation](openshift.md) - Registry credentials, `ksp up` flags and troubleshooting, plus the `hosting` claims used on Stakater-managed hubs
- [Configuration](configuration.md) - Post-installation configuration
