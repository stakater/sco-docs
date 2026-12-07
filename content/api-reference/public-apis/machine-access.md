# MachineAccess

Lets a machine that is not one of your users join your organisation's [Mesh](./mesh.md) with a setup key instead of a browser sign-in. Use it for servers, CI runners and machines in another cloud that need private access to your platform services or to a virtual machine port.

## API Details

| Field | Value |
|-------|-------|
| **API Group** | `mesh.cloud.stakater.com` |
| **Version** | `v1` |
| **Kind** | `MachineAccess` |
| **Scope** | Namespace-scoped |

## What Gets Created

For each claim the platform provisions:

- A **machine group** named `<claim parameters name>-machines`. Every machine that enrols with the key lands in this group
- A **setup key** that adds the machine to that group on enrolment
- One **access policy** for the platform services you list under `services`, from the machine group to those services. The policy is created only when you list at least one service

The setup key is stored in your organisation's [Vault](./vault.md), in the `stakater` mount, in the property `setup-key`. For a claim in a project the path is `projects/<organisation>-<project>/machine-access/<claim name>`, so the people with access to the project can read it. For a claim at organisation level it is `org/machine-access/<claim name>`, readable by organisation administrators. The platform reports the path in `status.setupKey.secretPath` and does not write the key to a Secret in your project.

Access to a single virtual machine port is not granted by this claim. Grant it with a [MeshPolicy](./mesh-policy.md) whose source is the machine group. See [Connect a Machine Outside the Mesh to a Virtual Machine](../../how-to-guides/user/connect-machine-to-virtual-machine.md).

## Spec Parameters

All parameters are nested under `spec.parameters`.

### Required

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Bundle name. The machine group is `<name>-machines`. |

### Optional

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `services` | `array` of `string` | `[]` | Platform services the machines may reach: `s3` and `bao` on port `443`, `kcp` on port `6443`, and `vm-ssh` on port `22` of the virtual machines in the project. Leave empty to enrol machines without service access. |
| `ephemeral` | `boolean` | `true` | Remove a machine from the Mesh automatically when it disconnects. Set to `false` for machines that stay. |
| `type` | `string` | `reusable` | `reusable` or `one-off`. A `one-off` key enrols a single machine. |
| `expiresIn` | `integer` | `31536000` | Lifetime of the key in seconds (one year). |
| `usageLimit` | `integer` | `0` | Maximum number of enrolments with this key. `0` means unlimited. Ignored for `one-off` keys. |
| `revoked` | `boolean` | `false` | Set to `true` to stop new enrolments with this key. |

!!! note "Services in a project"
    `vm-ssh` refers to the virtual machines of one project, so list it only on a claim you create in a project. On an organisation-level claim, the policy for that service cannot resolve its destination group.

## Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `status.setupKey.setupKeyId` | `string` | ID of the setup key on the Mesh. The claim becomes Ready once this is set. |
| `status.setupKey.name` | `string` | Name of the setup key. |
| `status.setupKey.secretPath` | `string` | Path of the setup key in your organisation's Vault, under the `stakater` mount. The key is in the property `setup-key`. |

## Examples

### Enrol machines with access to the Vault

```yaml
apiVersion: mesh.cloud.stakater.com/v1
kind: MachineAccess
metadata:
  name: ci-runners
spec:
  parameters:
    name: ci-runners
    services:
      - bao
```

### Enrol machines with no service access

Use this form when you grant access yourself with a [MeshPolicy](./mesh-policy.md), for example to one virtual machine port:

```yaml
apiVersion: mesh.cloud.stakater.com/v1
kind: MachineAccess
metadata:
  name: azure-qa
spec:
  parameters:
    name: azure-qa
    ephemeral: false
```

### Verify

```bash
kubectl get machineaccess azure-qa
kubectl get machineaccess azure-qa -o jsonpath='{.status.setupKey.setupKeyId}'
```

## How-to Guide

[Connect a Machine Outside the Mesh to a Virtual Machine](../../how-to-guides/user/connect-machine-to-virtual-machine.md)

## Related

- [Mesh](./mesh.md) — the Mesh the machines join.
- [MeshPolicy](./mesh-policy.md) — grants the machine group access to a destination group.
- [Virtual Machine](./virtual-machine.md) — `ports.mesh` opens a port on one virtual machine to the Mesh.
- [Vault](./vault.md) — holds the setup key.
