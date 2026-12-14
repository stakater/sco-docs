# IAM Technical User

Creates a technical user, a non-human identity for automation such as CI pipelines, with access to your organisation or to one project. The platform writes its credentials to your organisation's Vault.

## API Details

| Field | Value |
|-------|-------|
| **API Group** | `iam.cloud.stakater.com` |
| **Version** | `v1` |
| **Kind** | `TechnicalUser` |
| **Scope** | Namespace-scoped |

## Spec Parameters

All parameters are nested under `spec.parameters`. None is required.

`metadata.name` becomes part of the technical user's identity: the client id is `tu-<name>`.

### Optional

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `description` | `string` | | What the technical user is for. At most 255 characters |
| `scope.workspace` | `string` | `org` | Where the technical user gets access: `org` for your organisation or `project` for one project |
| `scope.project` | `string` | | Name of the project. Required when `scope.workspace` is `project`. At most 63 characters |
| `access` | `string` | `read` | Permission level: `read`, `deploy` or `admin`. `admin` is only allowed when `scope.workspace` is `project` |

`scope` cannot be changed after creation. To change it, delete the technical user and create a new one. `access` can be changed.

`key` and `mesh` are reserved for mesh enrolment, which is not available yet. They are hidden in the console and have no effect. `mesh.enabled` must stay `false`.

### Access Levels

No level can write the `iam.cloud.stakater.com` or `tenant.cloud.stakater.com` APIs (users, groups, technical users and projects), create role bindings or projects, or read the initial passwords of users.

In a **project**:

| Level | Allows |
|-------|--------|
| `read` | View the project's services, read its Secrets (service connection credentials) and open virtual machine consoles |
| `deploy` | Everything in `read`, plus create, change and delete the project's services |
| `admin` | Everything in `deploy`, plus write `ConfigMap` objects and view namespaces and events, for GitOps tools |

In your **organisation**:

| Level | Allows |
|-------|--------|
| `read` | View mesh, mesh resources and Vault |
| `deploy` | Everything in `read`, plus create, change and delete mesh groups and mesh policies. Mesh routes, routers and setup keys stay read-only |
| `admin` | Rejected |

Secrets in the organisation are not readable at any level.

## Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `status.vaultPath` | `string` | Path in your Vault that holds the credential bundle |
| `status.clientId` | `string` | Client id of the technical user (`tu-<name>`) |
| `status.identity` | `string` | Identity of the technical user. Projects and your organisation see it as the user `oidc:<identity>` |
| `status.ready` | `boolean` | `true` once the credentials exist, the access is in place and the bundle is in your Vault |
| `status.conditions` | `array` | Standard Kubernetes conditions |

### Credential Bundle

The bundle is a `kv-v2` entry in the `stakater` secrets engine, at `technical-users/<name>`:

| Key | Description |
|-----|-------------|
| `kubeconfig` | Ready-to-use kubeconfig for the technical user's project or organisation. It reads the client secret from the `TU_CLIENT_SECRET` environment variable and needs `curl` and `jq` on the `PATH` |
| `oidc_client_id` | The client id (`tu-<name>`) |
| `oidc_client_secret` | The client secret |
| `oidc_token_url` | Token endpoint for the client credentials grant |
| `identity` | The identity of the technical user |

The client secret does not expire and is not rotated, and `key.expiresIn` has no effect. To rotate it, delete the technical user and create it again. Access tokens last 5 minutes and are not refreshed, so the kubeconfig requests a new one on every call.

The Vault option (`bao.enabled`) must be on for the organisation. Without a Vault the technical user never becomes ready.

Organisation administrators can read `technical-users/<name>` by signing in to the Vault with the `org-admins` role (method **OIDC**, web UI). Project roles cannot open it. See the [Vault reference](./vault.md#organisation-folder) for signing in from the command line.

## Examples

### Project: Deploy Access

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: TechnicalUser
metadata:
  name: frontend-pipeline
spec:
  parameters:
    description: "Frontend deployment pipeline"
    access: deploy
    scope:
      workspace: project
      project: frontend
```

### Project: Admin Access for a GitOps Tool

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: TechnicalUser
metadata:
  name: gitops-frontend
spec:
  parameters:
    description: "GitOps tool for the frontend project"
    access: admin
    scope:
      workspace: project
      project: frontend
```

### Organisation: Read Access

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: TechnicalUser
metadata:
  name: audit-reader
spec:
  parameters:
    description: "Read-only view of the organisation"
```

## How-to Guide

[Create a Technical User](../../how-to-guides/user/create-technical-user.md)
