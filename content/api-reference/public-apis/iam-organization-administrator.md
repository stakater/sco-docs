# IAM Organization Administrator

Makes organization users organization administrators.

## API Details

| Field | Value |
|-------|-------|
| **API Group** | `iam.cloud.stakater.com` |
| **Version** | `v1` |
| **Kind** | `OrganizationAdministrator` |
| **Scope** | Namespace-scoped |

## Spec Parameters

All parameters are nested under `spec.parameters`. None is required.

### Optional

| Field | Type | Description |
|-------|------|-------------|
| `users` | `string[]` | Usernames of the people who become organization administrators. On this platform a user's username is their email address, for example `jane.doe@acmecorp.example.com`. Each person must already be an [organization user](iam-user.md) |

The claim only adds people to the role. It does not create users, and it does not change a user's access to a project: that comes from the project's `access` list.

## What an Organization Administrator Can Do

Everyone listed in `users` holds the organization administrator role:

| Access | What it covers |
|--------|----------------|
| Platform services | Full control of the cloud APIs enabled in your organization: users, groups, administrators, projects and the other organization-level claims |
| Usage data | Read access to the usage data of every project |
| Organization | Access to the organization itself, so the person can sign in and apply claims |
| Organization Vault | The administrator role in the organization's [Vault](vault.md), including reading the credentials of technical users |

Organization administrators are the only people who can create projects and change a project's `access` list. See [Organization Administration](../../cloud-user-guide/organization-administration.md).

## Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `status.roles` | `string[]` | Organization roles granted to the listed users |
| `status.conditions` | `array` | Standard Kubernetes conditions |

## Examples

### One Administrator

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: OrganizationAdministrator
metadata:
  name: platform-team
spec:
  parameters:
    users:
      - maria@acmecorp.example.com
```

### Several Administrators

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: OrganizationAdministrator
metadata:
  name: platform-team
spec:
  parameters:
    users:
      - maria@acmecorp.example.com
      - jamal@acmecorp.example.com
```

## Behaviour Notes

- **Several claims add up.** You can keep one claim per team. A person who is listed in any claim is an administrator.
- **Removing a person revokes the role.** Take them out of `users`, or delete the claim. Their organization roles are removed with it.
- **The first administrator is a claim too.** Your platform administrator names the first administrator when your organization is created. The platform then creates a `User` named `initial-admin` and an `OrganizationAdministrator` named `initial-administrator` for them. From then on they are yours: change or delete them like any other claim, for example to off-board that person. Organizations created on older releases have no such claims, and their first administrator keeps the role.
- **Keep at least one administrator.** If every administrator is removed, nobody in the organization can create projects or change project access, so ask your platform administrator for help.

## How-to Guide

See [How to Add an Organization Administrator](../../how-to-guides/user/add-organization-administrator.md).
