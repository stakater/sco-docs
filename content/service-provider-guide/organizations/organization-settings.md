# Organization Settings and Responsibilities

An organization is set up and owned by the platform provider, and run by the organization's own administrators. This page lists the settings you choose in the organization claim, what each one means for the organization, and where your responsibility ends and the organization administrator's begins.

For the steps to create an organization, see [the creation guide](creating-organizations.md).

---

## Who Owns What

| | Platform provider | Organization administrator | Project user |
|---|---|---|---|
| **Owns** | The organization claim and everything it switches on: mesh, Vault, audit, support, network assignments | The organization's users, groups, administrators, projects and project access | The services in the projects they can access |
| **Acts through** | The organization claim on the hosting cluster | Claims in the organization (`User`, `Group`, `OrganizationAdministrator`, `Project`) | Claims in their project |
| **Cannot** | Does not manage the organization's day-to-day access | Cannot change organization settings, or turn the mesh or the Vault on or off | Cannot change project access |

The settings below live in the organization claim on the hosting cluster, so every change to them goes through you.

---

## Settings in the Organization Claim

All settings are under `spec.parameters`. See [Step 1](creating-organizations.md#step-1-apply-the-organization-claim) for a full claim.

| Setting | Default | What it does for the organization |
|---------|---------|-----------------------------------|
| `adminEmail` | required | The first organization administrator. See [Handing Over the First Administrator](#handing-over-the-first-administrator) |
| `mesh.enabled` | `true` | Provisions the organization's default mesh. Takes effect only on a hub that runs the platform mesh (`meshPlatform.enabled` on the `KubeStackConfig` claim, off by default on `scobasic`). On any other hub the organization has no mesh, whatever you set |
| `mesh.gatewayEnabled` | `true` | Creates a shared mesh gateway for private cluster and service routes. Requires `mesh.enabled` |
| `mesh.name`, `mesh.gatewayName` | `<org>-default-mesh`, `<org>-mesh-gateway` | Overrides the default names. `gatewayName` is the network name that downstream routes target |
| `bao.enabled` | `true` | Provisions the organization's Vault, named `<org>-default-bao`. Without it, services that store credentials have nowhere to put them |
| `bao.name` | `<org>-default-bao` | Overrides the Vault name |
| `audit.enabled` | `true` | Deploys the organization's audit log and routes `/audit` for its projects. Takes effect only on clusters that enable audit in the platform configuration. Set `false` to opt the organization out |
| `authzRelay.enabled` | `true` | Deploys the authorisation relay for virtual machine subresources such as console access. Requests are authorised against the organization |
| `customerAdmin.mode` | platform default | Scope of the customer-admin role on the organization's hosted clusters: `restricted` or `full` (also grants the built-in `cluster-admin`). A per-cluster mode overrides it |
| `externalNetworks` | none | External networks the organization's projects may use. The networks must already exist. Projects pick one with `network.externalRef` |
| `access` | none | Organization roles for further users and groups, set by you. Service roles also grant access to the matching service over the mesh. Any organization access grants mesh reachability to the organization's API |
| `support.enabled`, `support.jsmOrganizationId` | off | Lists the organization's support tickets on the console Support page. Takes effect only on a hub with the support integration enabled |

!!! warning
    `support.jsmOrganizationId` decides whose tickets the console shows. It must be the numeric ID of this organization's customer. A wrong ID shows another customer's tickets.

!!! warning
    Decide on `mesh.enabled` when you create the organization. Turning the mesh off later on an existing organization can leave mesh resources stuck on deletion.

Other fields in the claim name the identity realm, the workspace and their provider configurations. They are set at creation and left alone after that.

---

## Handing Over the First Administrator

`adminEmail` names the first organization administrator. The platform creates them as two claims in the organization's `default` namespace, the same as any administrator the organization adds later:

| Claim | Name |
|-------|------|
| `User` | `initial-admin` |
| `OrganizationAdministrator` | `initial-administrator` |

The platform creates them once. When `status.admin.bootstrapped` is `true`, they belong to the organization: the administrators can change or delete them, and the platform does not put them back. Do not recreate them for an organization that has handed them over.

The initial password is in `status.admin.passwordBase64`. Hand it over as described in [Step 3](creating-organizations.md#step-3-hand-over-to-the-organization-administrator). Organizations created on older releases have no such claims, and `status.admin.bootstrapped` is absent for them.

From this point the organization administrator can add further administrators with an [`OrganizationAdministrator` claim](../../how-to-guides/user/add-organization-administrator.md). You do not need to.

---

## What You Stay Responsible For

After handover the organization administrator runs the organization. You still own the parts they cannot reach:

| Area | Your responsibility |
|------|---------------------|
| **Mesh** | The platform mesh on the hub, and the organization's mesh and gateway. If people cannot reach their projects over the mesh, the cause is on your side |
| **Vault** | The organization's Vault: that it is provisioned, initialised and healthy. Organization administrators and project users only sign in to it |
| **Settings** | Every change to the settings above. Ask the organization administrator before you turn off something they use |
| **Support** | The mapping of the organization to its support tickets |
| **Lifecycle** | Deleting the organization |
| **Platform versions** | Which package and feature versions the hub runs, and with them which settings are available |

What you do not do: add or remove the organization's users, groups or projects, or decide who can access a project. That is the organization administrator's job, and the claims they apply do not need your involvement.

---

## Checking an Organization

```bash
kubectl get organizations.infrastructure.stakater.com -n kcp-sco-orgs acme-corp
```

The organization is ready when `READY` is `True`. To see what the claim has switched on:

```bash
kubectl get organizations.infrastructure.stakater.com -n kcp-sco-orgs acme-corp \
  -o jsonpath='{.status.mesh}{"\n"}{.status.bao}{"\n"}{.status.admin.bootstrapped}{"\n"}'
```

`status.mesh` and `status.bao` carry `enabled` and the name once the mesh and the Vault are provisioned, and are absent when the setting is off. If you enabled the mesh in the claim but `status.mesh` stays absent, check first that the hub runs the platform mesh. `status.admin.bootstrapped` is `true` once the first administrator has been handed over, and absent on organizations created on older releases.

---

## What's Next?

- [Creation guide](creating-organizations.md) - Apply the organization claim
- [Organization Identity](keycloak-realms.md) - How an organization's sign-in is isolated
- [Project Architecture](../projects/project-architecture.md) - How projects fit into an organization
- [Organization Administration](../../cloud-user-guide/organization-administration.md) - The organization administrator's side of this page
