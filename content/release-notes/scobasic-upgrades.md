# Upgrading `scobasic` Between Versions

Which version of the platform to upgrade a `scobasic` installation to, which
upgrades are tested, and what each one needs before and after it. The upgrade
commands are the same for every version, see
[Upgrading the platform](../installation/scobasic.md#upgrading-the-platform).

## Which version to upgrade to

What you upgrade is the Helm chart `crossplane-package-ksp-system`. This page
calls a version of it a `ksp-system` version. Each version installs one fixed
pair of platform packages. Some versions carry a platform release, which has
its own [release notes](index.md). See which version the cluster runs:

```bash
helm list -n ksp-system
```

The `CHART` column shows it, for example
`crossplane-package-ksp-system-0.0.57`.

| `ksp-system` | Platform release | `kubestack-config` | `kubestack-plus` | Status |
|---|---|---|---|---|
| 0.0.61 | 1.4.0 | 0.9.26 | 0.1.6 | Supported. **Upgrade to this version** |
| 0.0.60 | | 0.9.16 | 0.1.5 | Supported |
| 0.0.59 | | 0.9.9 | 0.1.5 | **Not supported.** Do not install it, and do not upgrade to it |
| 0.0.58 | | 0.9.7 | 0.1.5 | **Not supported.** Do not install it, and do not upgrade to it |
| 0.0.57 | [1.3.0](1.3.0.md) | 0.8.28 | 0.1.1 | Supported |
| 0.0.56 | | 0.8.10 | 0.1.1 | Supported |
| 0.0.55 | | 0.8.5 | 0.1.1 | Supported |
| 0.0.53 | | 0.7.5 | 0.0.73 | Supported |
| 0.0.49 | | 0.4.34 | 0.0.70 | Supported |
| 0.0.45 | | 0.4.6 | 0.0.68 | Supported |
| 0.0.43 | | 0.3.44 | 0.0.65 | Supported |
| 0.0.40 | | 0.3.15 | 0.0.59 | Supported |
| 0.0.39 | | 0.3.8 | 0.0.59 | Supported |

Three things to know about this table:

- **0.0.58 and 0.0.59 are not supported.** On a cluster whose `KubeStackConfig`
  claim has `aws.enabled: false`, they make every organization that has its
  own Vault not ready. If the cluster already runs one of them, see
  [If the cluster already runs 0.0.58 or 0.0.59](#if-the-cluster-already-runs-0058-or-0059).
- **A version is not supported only because the registry has it.** The
  registry also holds versions that are not in this table. Do not install a
  version, and do not upgrade to it, unless it is listed as supported.
- **A supported version can have a gap that a later version closes**, so do
  not stop below 0.0.60:
    - On 0.0.53 and earlier, a new organization with default settings does
      not become ready, because a chart it installs cannot be pulled. See
      [Images or charts cannot be pulled](../installation/scobasic.md#images-or-charts-cannot-be-pulled).
    - On 0.0.56 and 0.0.57, the Vault of an organization cannot unseal on a
      cluster where `openbao.<apps-domain>` resolves to a public address. The
      organization then stays not ready. 0.0.60 closes this gap.

The list of supported versions is the file `supported.yaml` in the GitHub
repository `stakater/registry`. The GitHub account that has registry access can
read that repository. Sign in to GitHub with it and open
`https://github.com/stakater/registry/blob/main/supported.yaml`:

- `combinations` lists the supported versions, each as `kspSystemChart`.
  Upgrade to the highest one.
- `unsupported` lists versions that are in the registry and must not be
  installed, each with the reason.

If that file and the table above differ, the file is right.

## Tested jumps

An upgrade is tested as a jump from one version to another. These jumps were
tested in place, on `scobasic` clusters that install from the distribution
registry:

| From | To | Read first |
|---|---|---|
| 0.0.53 | 0.0.56 | [From 0.0.53 to 0.0.56](#from-0053-to-0056) |
| 0.0.56 | 0.0.57 (release 1.3.0) | [From 0.0.56 to 0.0.57](#from-0056-to-0057) |
| 0.0.57 (release 1.3.0) | 0.0.60 | [From 0.0.57 to 0.0.60](#from-0057-to-0060) |
| 0.0.59 | 0.0.60 | [If the cluster already runs 0.0.58 or 0.0.59](#if-the-cluster-already-runs-0058-or-0059) |
| 0.0.60 | 0.0.61 (release 1.4.0) | [From 0.0.60 to 0.0.61](#from-0060-to-0061) |

To cross several versions, take these jumps one after the other, and check the
result after each one. For a jump that is not in the table, for example from
0.0.55, or from 0.0.49 or earlier, contact us before you upgrade.

The test clusters had `aws.enabled: false` in the `KubeStackConfig` claim and
the platform mesh off. Organization meshes were not part of the tests.

## What each jump needs

### Before every jump

If the claim has `dns.type: byo`, check that it names the domain for hosted
OpenShift clusters. From `ksp-system` 0.0.53 on the platform requires it:

```bash
oc get kubestackconfig -A -o custom-columns='NAME:.metadata.name,DNS:.spec.parameters.dns.type,HOSTED-CLUSTER-DOMAIN:.spec.parameters.openshiftCluster.internal.baseDomain'
```

If `DNS` is `byo` and `HOSTED-CLUSTER-DOMAIN` is `<none>`, add
`openshiftCluster.internal.baseDomain` to the claim before you upgrade, see
[Certificates and DNS](../installation/scobasic.md#certificates-and-dns).
Otherwise, the platform stops applying the claim after the upgrade, see
[Troubleshooting](../installation/scobasic.md#the-claim-reports-dnstype-is-byo).

If the cluster runs a version below 0.0.57, first read the
[Breaking Changes of Release 1.3.0](1.3.0.md#breaking-changes) and do what they
list under "Before you upgrade". `ksp-system` 0.0.57 carries the
`kubestack-config` of that release, 0.8.28, and `kubestack-plus` 0.1.1. 0.0.55
and 0.0.56 carry earlier versions that already hold part of its changes.

### From 0.0.53 to 0.0.56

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

### From 0.0.56 to 0.0.57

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

### From 0.0.57 to 0.0.60

This jump carries the breaking change of platform release 1.4.0, see its
[release notes](index.md): the Postgres backup package moves
to an Application of its own. Unprotected, the move deletes the Configuration
`package-postgres-backup` with its definition, and with the definition every
Postgres backup object (`xpostgresbackups.infrastructure.stakater.com`) on the
cluster. On an installation from the registry, protect the package by hand.
Run this directly before the `helm upgrade` command:

```bash
oc get xpostgresbackups.infrastructure.stakater.com -A
oc annotate configurations.pkg.crossplane.io package-postgres-backup \
  argocd.argoproj.io/sync-options=Prune=false,Delete=false
```

Keep the list the first command prints. Leave the annotation in place after
the upgrade: from 0.0.60 on, the platform sets it itself.

After the upgrade:

- `oc get xpostgresbackups.infrastructure.stakater.com -A` lists the same
  objects as before.
- The Application `crossplane-package-postgres-backup` is new, and the
  Application `operator-catalogs` is gone. Both belong to the new version.
- The claim accepts `certificate.patchDefaultIngress` and
  `certificate.patchApiServer`, see
  [Keeping the default router and API server certificates](../installation/scobasic.md#keeping-the-default-router-and-api-server-certificates).
- With `aws.enabled: false`, each organization Vault has one object that
  shows `SYNCED` `False`, and its nightly snapshot job fails:

    ```bash
    oc get xawsbackupbuckets.infrastructure.stakater.com
    ```

    The objects are named `<organization>-bao-backups`. The platform prepares
    a backup of the Vault to AWS also on a cluster without AWS. The
    organization and its Vault are ready all the same. This is not new in
    0.0.60, and there is nothing to do.

### From 0.0.60 to 0.0.61

This jump needs no extra step before the upgrade.

During the upgrade, an organization can show `READY` `False` for about a
minute while its packages change. Its Vault pods are not restarted by the
upgrade.

After the upgrade:

- No Application is new, and none is gone.
- A cluster that runs the community External Secrets operator keeps it, at the
  same version.

## If the cluster already runs 0.0.58 or 0.0.59

Move the cluster to 0.0.60 first, then to 0.0.61 as a jump of its own. What
you do first depends on the `aws.enabled` setting of the `KubeStackConfig`
claim:

```bash
oc get kubestackconfig -A -o custom-columns='NAME:.metadata.name,AWS:.spec.parameters.aws.enabled'
```

- `AWS` shows `true` or `<none>`: follow the [upgrade steps](../installation/scobasic.md#upgrade-steps).
- `AWS` shows `false`: repair the cluster as described below, then upgrade.

With `aws.enabled: false`, these two versions remove a part of the platform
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

1. Upgrade to 0.0.60 with the [upgrade steps](../installation/scobasic.md#upgrade-steps). You do not need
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
0.0.59, check that they exist. The jump into these versions deleted the
Postgres backup package and installed it again, as described under
[From 0.0.57 to 0.0.60](#from-0057-to-0060):

```bash
oc get xpostgresbackups.infrastructure.stakater.com -A
```

If the list is not what you expect, contact us.
