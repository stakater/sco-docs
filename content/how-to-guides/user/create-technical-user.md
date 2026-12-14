# How to Create a Technical User

Learn how to create a technical user, a non-human identity that automation such as a CI pipeline uses to reach your organisation or one of its projects, and how to read the credentials the platform generates for it.

Dana, a platform engineer at ACME Corp, needs her deployment pipeline to apply claims to the `frontend` project. She does not want the pipeline to run with anyone's personal login, which expires and carries that person's access.

## Prerequisites

- Access to your organisation's project
- The `technicaluser.iam.cloud.stakater.com` API available
- `kubectl` configured with your organisation project kubeconfig
- A Vault for your organisation. The platform writes the credentials there, so the Vault option (`bao.enabled`, on by default) must be on in the organisation's settings. Without a Vault the technical user never becomes ready. If your organisation has none, ask your organisation administrator to enable it
- For a project-scoped technical user: the [project](create-project.md) already exists

## What Gets Created

When you create a `TechnicalUser` claim, the platform provisions:

- A **technical user** in your organisation's identity provider, with the client id `tu-<name>`
- **Access** for that identity to your organisation or to one project, at the level you choose
- A **credential bundle** in your organisation's Vault, at `stakater/technical-users/<name>`

Nothing else is configurable. The platform works out the rest from your organisation.

## Step 1: Define Your `TechnicalUser` Claim

Create a file named `technical-user.yaml`. This claim gives a pipeline `deploy` access to the `frontend` project:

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

`metadata.name` becomes part of the technical user's identity: the client id is `tu-frontend-pipeline`.

### Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `description` | No | | What the technical user is for. At most 255 characters |
| `scope.workspace` | No | `org` | `org` for your organisation or `project` for one project |
| `scope.project` | When `scope.workspace` is `project` | | Name of the project. At most 63 characters |
| `access` | No | `read` | Permission level: `read`, `deploy` or `admin`. `admin` is only available for a project |

!!! note
    `scope` cannot be changed after you create the technical user. To move a technical user to another project, or between your organisation and a project, delete the claim and create a new one. `access` can be changed.

### Access Levels

No level can manage users, groups, technical users or projects, create role bindings or projects, or read the initial passwords of users.

For a **project**:

| Level | Allows |
|-------|--------|
| `read` | View the project's services, read its Secrets (the connection credentials of your services) and open virtual machine consoles |
| `deploy` | Everything in `read`, plus create, change and delete the project's services |
| `admin` | Everything in `deploy`, plus write `ConfigMap` objects and view namespaces and events. Intended for GitOps tools |

For your **organisation**:

| Level | Allows |
|-------|--------|
| `read` | View your organisation's mesh, mesh resources and Vault |
| `deploy` | Everything in `read`, plus create, change and delete mesh groups and mesh policies. Mesh routes, routers and setup keys stay read-only |
| `admin` | Not available |

Secrets in the organisation are not readable at any level.

!!! note
    Mesh enrolment for technical users is not available yet. Leave the `mesh` and `key` parameters out of your claim.

## Step 2: Apply the Claim

```bash
kubectl apply -f technical-user.yaml
```

## Step 3: Verify the Technical User

Check that the technical user is ready and note where its credentials are:

```bash
kubectl get technicaluser frontend-pipeline -o jsonpath='{.status}'
```

Once ready, the status looks like this:

```json
{"clientId":"tu-frontend-pipeline","identity":"tu-frontend-pipeline@acme.technicaluser.stakater","ready":true,"vaultPath":"stakater/technical-users/frontend-pipeline"}
```

| Field | Description |
|-------|-------------|
| `vaultPath` | Where the credential bundle is stored in your Vault |
| `clientId` | The client id of the technical user (`tu-<name>`) |
| `identity` | The technical user's identity. Projects and your organisation see it as the user `oidc:<identity>` |
| `ready` | `true` once the credentials exist, the access is in place and the bundle is in your Vault |

## Step 4: Find the Credentials

The platform writes the credential bundle to your organisation's Vault, in the `stakater` secrets engine, at `technical-users/<name>`. This is the `vaultPath` from the previous step. The bundle holds these keys:

| Key | Description |
|-----|-------------|
| `kubeconfig` | A ready-to-use kubeconfig for the technical user's project or organisation |
| `oidc_client_id` | The client id (`tu-<name>`) |
| `oidc_client_secret` | The client secret |
| `oidc_token_url` | The token endpoint that issues access tokens for the client id and secret |
| `identity` | The technical user's identity |

!!! note
    Organisation administrators can read the `technical-users` folder. Open your Vault in a browser, choose method **OIDC**, type `org-admins` in **Role**, and sign in. The project roles give access to your project folders only, not to this folder. `bao login -method=oidc` does not work for `org-admins`; see [Organisation folder](../../api-reference/public-apis/vault.md#organisation-folder) for how to use the CLI with a token copied from the web UI. Automation receives the bundle through your organisation's secret store integration, so ask your platform administrator to sync the keys your automation needs.

!!! tip
    Keep `oidc_client_secret` in the secret store of the automation that uses it. Anyone who can read the secret can act as the technical user.

## Step 5: Use the Technical User with kubectl

Once the automation has the bundle, save the `kubeconfig` value to a file such as `tu.kubeconfig`.

The kubeconfig does not contain the client secret. Each time it is used, it requests a short-lived access token from the token endpoint, and it reads the client secret from the `TU_CLIENT_SECRET` environment variable. The kubeconfig does not authenticate until you set it:

```bash
export TU_CLIENT_SECRET='<value of oidc_client_secret>'

kubectl --kubeconfig tu.kubeconfig auth whoami
```

The command prints the technical user's identity. Use `auth whoami` to check the credentials, because it works at every access level. What other commands return depends on the access level: for example, only `admin` can view namespaces.

The machine that runs the automation needs `curl` and `jq` on its `PATH`. If your platform uses a private certificate authority, the kubeconfig already carries what the token request needs, so the machine does not have to trust that authority itself. A failed token request, for example a wrong secret, prints the error from `curl` and the command fails.

### Expiry and Rotation

- The client secret does not expire and is not rotated. The `key.expiresIn` parameter has no effect.
- To rotate the secret, delete the claim and create it again. The new technical user gets a new secret, and anything that used the old one stops working.
- Access tokens last 5 minutes and are not refreshed. This is why the kubeconfig requests a new token on every call instead of storing one.

## Full Examples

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

Without `scope`, the technical user gets access to your organisation:

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: TechnicalUser
metadata:
  name: audit-reader
spec:
  parameters:
    description: "Read-only view of the organisation"
```

## Deleting a Technical User

Delete the claim to remove the technical user and its access:

```bash
kubectl delete technicaluser frontend-pipeline
```

Anything that still uses its credentials stops working.

## What's Next?

- [Access Your Organisation's Vault](access-vault.md) - How your organisation's Vault is organised
- [Create a Project](create-project.md) - Create the project a technical user works in
- [Create an IAM User](create-iam-user.md) - Create accounts for people instead of automation
- [Technical User API Reference](../../api-reference/public-apis/iam-technical-user.md) - Every parameter and status field
