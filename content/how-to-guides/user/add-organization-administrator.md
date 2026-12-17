# How to Add an Organization Administrator

Learn how to make another person an organization administrator with an `OrganizationAdministrator` claim, and how to remove one again.

Maria, an organization administrator at ACME Corp, is going on leave. She wants Jamal, who already has an organization user, to be able to create projects and change project access while she is away.

## Prerequisites

- You are an organization administrator. The first one is named by your platform administrator when the organization is created
- The `organizationadministrator.iam.cloud.stakater.com` API available
- `kubectl` configured with your organization project kubeconfig
- The person already has an organization user. If not, [create one](create-iam-user.md) first

## What Gets Created

When you create an OrganizationAdministrator claim, the platform grants the people in `users`:

- The organization administrator role, so they can create projects, manage users and groups, and change project access
- Read access to the usage data of every project
- The administrator role in your organization's Vault, including the credentials of technical users

The claim does not give anyone access to a project's resources by itself. Administrators who also need to work in a project are added to that project's `access` list like everyone else.

## Step 1: Define Your Claim

Create a file named `administrators.yaml`:

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: OrganizationAdministrator
metadata:
  name: platform-team
spec:
  parameters:
    users:
      - jamal@acmecorp.example.com
```

`users` takes usernames, which on this platform are email addresses. The name of the claim is yours to choose. Use one claim per team if that helps you keep track of who is listed why.

## Step 2: Apply the Claim

```bash
kubectl apply -f administrators.yaml
```

## Step 3: Verify the Administrator

```bash
kubectl get organizationadministrator.iam.cloud.stakater.com platform-team
```

```text
NAME            SYNCED   READY   COMPOSITION   AGE
platform-team   True     True    ...           1m
```

The claim is ready when `READY` is `True`. The roles the platform granted are in the status:

```bash
kubectl get organizationadministrator.iam.cloud.stakater.com platform-team -o jsonpath='{.status.roles}'
```

Ask Jamal to sign in with the organization project kubeconfig or the console and create or list a project to confirm the role works.

!!! note
    The Vault access follows shortly after the claim is `Ready`. If Jamal can sign in to the console but not to the Vault straight away, wait a few minutes and try again.

## Step 4: Remove an Administrator

Take the person out of `users` and apply the claim again, or delete the claim to remove everyone it lists:

```bash
kubectl delete organizationadministrator.iam.cloud.stakater.com platform-team
```

Their organization roles are removed with the claim. Their organization user stays, and so does any access they hold through a project's `access` list. To take that away, edit the project, or [disable or remove the user](../../cloud-user-guide/authentication/managing-users.md#disabling-or-removing-a-user).

!!! warning
    Keep at least one administrator. If every administrator is removed, nobody in the organization can create projects or change project access, so ask your platform administrator for help.

## Full Example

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

## What's Next?

- [Organization Administration](../../cloud-user-guide/organization-administration.md) - What you own as an organization administrator
- [Create an IAM User](create-iam-user.md) - Add the person's organization user
- [Create a Project](create-project.md) - Create a project and set who can access it
- [API Reference: IAM Organization Administrator](../../api-reference/public-apis/iam-organization-administrator.md) - All parameters and status fields
