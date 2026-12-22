# Next Release (Version Not Decided)

!!! warning "Draft"
    This page describes a change that is planned for the next platform release. It is not released yet, and its content can still change. Do not plan an upgrade from it. The version number and the full release notes follow when the release is made.

Machine-readable form: [`next.json`](next.json) (`status: draft`).

## Breaking Changes

### On OpenShift, the Red Hat External Secrets Operator Is the Default

On OpenShift, the Red Hat External Secrets Operator is now the default. To keep the community operator on OpenShift, set `externalSecrets.operator: community` before upgrading. Outside OpenShift the default stays `community`. Both options install through Operator Lifecycle Manager (OLM), and `community` is the `external-secrets-operator` v0.11.0 from the community-operators catalog, which its upstream project has archived. A cluster without OLM has no working External Secrets option today.

**Affects:** a `KubeStackConfig` on OpenShift (`spec.parameters.platform: ocp`, the default) that does not set `spec.parameters.externalSecrets.operator`, on a cluster that runs the community External Secrets Operator. This is the case for every cluster installed without the field before this release.

**Impact if you do nothing:** the platform switches the charts `external-secrets-operator` and `external-secrets-instance` to the versions that install the Red Hat operator. The Red Hat operator cannot be installed over the community operator, so External Secrets on the cluster can stop working.

**Before the upgrade:**

1. Check the operator your cluster runs:

    ```bash
    kubectl get csv -A | grep -i external-secrets
    ```

1. If it is the community operator (`external-secrets-operator.v0.11.0` or another community version), add the field to the `KubeStackConfig`:

    ```yaml
    spec:
      parameters:
        externalSecrets:
          operator: community
    ```

1. If your `KubeStackConfig` already sets `externalSecrets.operator`, nothing changes for you.

**After the upgrade:**

- `kubectl get csv -A | grep -i external-secrets` shows the same operator and version as before.
- `kubectl get clustersecretstores` shows every store with `READY True`.

## Configuration and API Changes

### Changed

| Interface | Change |
|-----------|--------|
| `KubeStackConfig` `spec.parameters.externalSecrets.operator` | Unset now means `redhat` on OpenShift and `community` on any other platform. An explicit value works as before |
