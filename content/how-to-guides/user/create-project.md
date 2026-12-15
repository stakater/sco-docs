# How to Create a Project

Learn how to create an isolated project in your organisation.

Alex, a platform user at ACME Corp, needs a dedicated environment to deploy applications and provision cloud services. A project provides network isolation, role-based access, and quota controls for your team's resources.

## Prerequisites

- Access to your organisation's SCO platform
- The `project.tenant.cloud.stakater.com` API available
- `kubectl` configured with your organisation project kubeconfig

## What Gets Created

When you create a Project claim, the platform provisions:

- An isolated **project environment** scoped to your team
- Configurable resource **quota** for the project
- **Network isolation** with your chosen CIDR block
- **Identity groups** for read-only and admin access
- **Role-based access control** within the project

## In the Console

Select **Projects** in the sidebar, then **Create**. The form asks for the same values as the claim below: a project name, the network with its CIDR range, and the access entries further down.

![The Create a new project form, with the project name and the network CIDR filled in]({{ screenshot: project-create-filled }})

Choose a CIDR range that no other project in your organisation uses. The platform does not check ranges for overlap.

## Step 1: Define Your Project Claim

Create a file named `project.yaml` with the following minimal configuration:

```yaml
apiVersion: tenant.cloud.stakater.com/v1
kind: Project
metadata:
  name: my-project
spec:
  parameters:
    name: my-project
    network:
      name: app-network
      cidr: 10.0.0.0/16
```

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `parameters.name` | Project name used for resource naming |
| `parameters.network.cidr` | CIDR block for the project network (e.g., `10.0.0.0/16`). Required in the default `udn` network mode. Choose one that no other project in your organisation uses |

### Optional Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `parameters.network.mode` | `udn` | `udn` (Isolated network, virtual machines only), `native` (Standard network) or `external`. The console offers only the modes your platform supports. See [Network Modes](../../cloud-user-guide/projects/creating-projects.md#network-modes) |
| `parameters.network.name` | `default` | Name of the project network, `udn` mode only |
| `parameters.tenantQuota` | `small` | Quota size for the project (`small`, `medium`, `large`) |
| `parameters.access` | — | Role-based access entries for users and groups |

## Step 2: Add Access Control (Optional)

To grant specific users and groups access to the project, add an `access` block:

```yaml
apiVersion: tenant.cloud.stakater.com/v1
kind: Project
metadata:
  name: my-project
spec:
  parameters:
    name: my-project
    network:
      name: app-network
      cidr: 10.0.0.0/16
    tenantQuota: small
    access:
      - role: platform-services-admin
        groups:
          - platform-admins
        users:
          - alex@acmecorp.example.com
      - role: platform-services-view
        groups:
          - developers
```

Each entry in `access` specifies a `role` and lists `users` or `groups` to bind to that role within the project:

- `role`: use a platform role from [Project Roles](../../cloud-user-guide/projects/creating-projects.md#project-roles). In the console it is a select with a description of each role. The built-in roles `cluster-admin`, `admin`, `edit` and `view`, labelled *unrestricted*, grant far broader rights; use them only when no platform role fits.
- `users`: email addresses only, the address each person signs in with.
- `groups`: group names only, exactly as each group was created (its `metadata.name`), for example `platform-admins`.

The platform rejects a `users` value that is not an email address, and a `groups` value that is not a group name, when you apply the project.

!!! note
    Mesh and virtual machine access (SSH, RDP) is granted through groups only, to groups with the `compute-user`, `admin` or `cluster-admin` role. People listed under `users` do not get it.

The same entries also grant access to the project's folder in your organisation's Vault: `platform-services-admin` and `secrets-user` can read and write it, `platform-services-view` and `secrets-viewer` can read it. The Vault roles to sign in with appear in `status.openbao.roles`; see [Vault: Project access](../../api-reference/public-apis/vault.md#project-access).

## Step 3: Apply the Claim

```bash
kubectl apply -f project.yaml
```

## Step 4: Verify the Project

Check that the project claim was created and is progressing:

```bash
kubectl get project my-project
```

Wait for the project to become ready:

```text
NAME         READY   SYNCED   AGE
my-project   True    True     2m
```

In the console, the project shows **Ready** next to its name. Its detail page lists the quota and the network, and the address, sign-in role and folder of the project in your organisation's Vault. To sign in and read the folder, see [Access the organisation Vault](access-vault.md).

![The detail page of a Ready project, showing its quota, network and Vault folder]({{ screenshot: project-detail }})

You can also describe the claim to inspect status conditions:

```bash
kubectl describe project my-project
```

## Full Example

The following example creates a project with multiple access roles:

```yaml
apiVersion: tenant.cloud.stakater.com/v1
kind: Project
metadata:
  name: team-dev
spec:
  parameters:
    name: team-dev
    network:
      name: dev-network
      cidr: 10.100.0.0/16
    tenantQuota: medium
    access:
      - role: platform-services-admin
        groups:
          - platform-admins
        users:
          - alex@acmecorp.example.com
      - role: platform-services-view
        groups:
          - developers
          - qa-team
```

## What's Next?

- [Create an IAM User](create-iam-user.md) - Add users to your organisation
- [Create an IAM Group](create-iam-group.md) - Organise users into groups
- [Provision a Virtual Machine](provision-virtual-machine.md) - Deploy a VM within your project
- [Provision an OpenShift Cluster](provision-openshift-cluster.md) - Provision an OpenShift cluster
