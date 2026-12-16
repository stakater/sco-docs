# Organisation Settings and Responsibilities

An organisation is set up and owned by the platform provider, and run by the organisation's own administrators. This page lists the settings you choose in the `Organization` claim, what each one means for the organisation, and where your responsibility ends and the organisation administrator's begins.

For the steps to create an organisation, see [Creating Organizations](creating-organizations.md).

---

## Who Owns What

| | Platform provider | Organisation administrator | Project user |
|---|---|---|---|
| **Owns** | The `Organization` claim and everything it switches on: mesh, Vault, audit, support, network assignments | The organisation's users, groups, administrators, projects and project access | The services in the projects they can access |
| **Acts through** | The `Organization` claim on the hosting cluster | Claims in the organisation (`User`, `Group`, `OrganizationAdministrator`, `Project`) | Claims in their project |
| **Cannot** | Does not manage the organisation's day-to-day access | Cannot change organisation settings, or turn the mesh or the Vault on or off | Cannot change project access |

The settings below live in the `Organization` claim on the hosting cluster, so every change to them goes through you.

---

## Settings in the Organization Claim

All settings are under `spec.parameters`. See [Step 1](creating-organizations.md#step-1-apply-the-organization-claim) for a full claim.

| Setting | Default | What it does for the organisation |
|---------|---------|-----------------------------------|
| `adminEmail` | required | The first organisation administrator. See [Handing Over the First Administrator](#handing-over-the-first-administrator) |
| `mesh.enabled` | `true` | Provisions the organisation's default mesh. Takes effect only on a hub that runs the platform mesh (`meshPlatform.enabled` on the `KubeStackConfig` claim, off by default on `scobasic`). On any other hub the organisation has no mesh, whatever you set |
| `mesh.gatewayEnabled` | `true` | Creates a shared mesh gateway for private cluster and service routes. Requires `mesh.enabled` |
| `mesh.name`, `mesh.gatewayName` | `<org>-default-mesh`, `<org>-mesh-gateway` | Overrides the default names. `gatewayName` is the network name that downstream routes target |
| `bao.enabled` | `true` | Provisions the organisation's Vault, named `<org>-default-bao`. Without it, services that store credentials have nowhere to put them |
| `bao.name` | `<org>-default-bao` | Overrides the Vault name |
| `audit.enabled` | `true` | Deploys the organisation's audit log and routes `/audit` for its projects. Takes effect only on clusters that enable audit in the platform configuration. Set `false` to opt the organisation out |
| `authzRelay.enabled` | `true` | Deploys the authorisation relay for virtual machine subresources such as console access. Requests are authorised against the organisation |
| `customerAdmin.mode` | platform default | Scope of the customer-admin role on the organisation's hosted clusters: `restricted` or `full` (also grants the built-in `cluster-admin`). A per-cluster mode overrides it |
| `externalNetworks` | none | External networks the organisation's projects may use. The networks must already exist. Projects pick one with `network.externalRef` |
| `access` | none | Organisation roles for further users and groups, set by you. Service roles also grant access to the matching service over the mesh. Any organisation access grants mesh reachability to the organisation's API |
| `support.enabled`, `support.jsmOrganizationId` | off | Lists the organisation's support tickets on the console Support page. Takes effect only on a hub with the support integration enabled |

!!! warning
    `support.jsmOrganizationId` decides whose tickets the console shows. It must be the numeric id of this organisation's customer. A wrong id shows another customer's tickets.

!!! warning
    Decide on `mesh.enabled` when you create the organisation. Turning the mesh off later on an existing organisation can leave mesh resources stuck on deletion.

Other fields in the claim name the identity realm, the workspace and their provider configurations. They are set at creation and left alone afterwards.

---

## Handing Over the First Administrator

`adminEmail` names the first organisation administrator. The platform creates them as two claims in the organisation's `default` namespace, the same as any administrator the organisation adds later:

| Claim | Name |
|-------|------|
| `User` | `initial-admin` |
| `OrganizationAdministrator` | `initial-administrator` |

The platform creates them once. When `status.admin.bootstrapped` is `true`, they belong to the organisation: the administrators can change or delete them, and the platform does not put them back. Do not recreate them for an organisation that has handed them over.

The initial password is in `status.admin.passwordBase64`. Hand it over as described in [Step 3](creating-organizations.md#step-3-hand-over-to-the-organization-administrator). Organisations created on older releases have no such claims, and `status.admin.bootstrapped` is absent for them.

From this point the organisation administrator can add further administrators with an [`OrganizationAdministrator` claim](../../how-to-guides/user/add-organisation-administrator.md). You do not need to.

---

## What You Stay Responsible For

After handover the organisation administrator runs the organisation. You still own the parts they cannot reach:

| Area | Your responsibility |
|------|---------------------|
| **Mesh** | The platform mesh on the hub, and the organisation's mesh and gateway. If people cannot reach their projects over the mesh, the cause is on your side |
| **Vault** | The organisation's Vault: that it is provisioned, initialised and healthy. Organisation administrators and project users only sign in to it |
| **Settings** | Every change to the settings above. Ask the organisation administrator before you turn off something they use |
| **Support** | The mapping of the organisation to its support tickets |
| **Lifecycle** | Deleting the organisation |
| **Platform versions** | Which package and feature versions the hub runs, and with them which settings are available |

What you do not do: add or remove the organisation's users, groups or projects, or decide who can access a project. That is the organisation administrator's job, and the claims they apply do not need your involvement.

---

## Checking an Organisation

```bash
kubectl get organizations.infrastructure.stakater.com -n kcp-sco-orgs acme-corp
```

The organisation is ready when `READY` is `True`. To see what the claim has switched on:

```bash
kubectl get organizations.infrastructure.stakater.com -n kcp-sco-orgs acme-corp \
  -o jsonpath='{.status.mesh}{"\n"}{.status.bao}{"\n"}{.status.admin.bootstrapped}{"\n"}'
```

`status.mesh` and `status.bao` carry `enabled` and the name once the mesh and the Vault are provisioned, and are absent when the setting is off. If you enabled the mesh in the claim but `status.mesh` stays absent, check first that the hub runs the platform mesh. `status.admin.bootstrapped` is `true` once the first administrator has been handed over, and absent on organisations created on older releases.

---

## What's Next?

- [Creating Organizations](creating-organizations.md) - Apply an `Organization` claim
- [Organisation Identity](keycloak-realms.md) - How an organisation's sign-in is isolated
- [Project Architecture](../projects/project-architecture.md) - How projects fit into an organisation
- [Organisation Administration](../../cloud-user-guide/organisation-administration.md) - The organisation administrator's side of this page
