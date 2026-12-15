# Serving the Technical User API

The `TechnicalUser` API (`technicaluser.iam.cloud.stakater.com`) lets organisation users create a non-human identity for automation such as a CI pipeline or GitOps tool. This page lists what the platform needs in place to serve that API, how to check each requirement, and what an incomplete setup looks like to the user.

For the user's side, see [How to Create a Technical User](../../how-to-guides/user/create-technical-user.md) and the [Technical User API reference](../../api-reference/public-apis/iam-technical-user.md).

---

## What the Platform Provisions

Each `TechnicalUser` claim results in the following. Nothing in this list is configured by the user.

| Resource | Where | Notes |
|----------|-------|-------|
| Identity client `tu-<name>` with a service account | The organisation's realm, `<org-id>-realm` | Confidential client. Only the client credentials grant is enabled |
| Workspace access for that identity | The organisation workspace, or one project workspace | A cluster role and bindings for the tier (`read`, `deploy` or `admin`), plus the built-in workspace access role |
| Credential bundle | The organisation's Vault, at `stakater/technical-users/<name>` | Holds the client id, client secret, token URL and a ready-to-use kubeconfig |
| Internal credential secrets | `crossplane-system` on the hosting cluster | `<xtu-name>-tu-client-secret` and `<xtu-name>-tu-bundle`, where `<xtu-name>` is the name of the backend resource (see [Where It Goes Wrong](#where-it-goes-wrong)). They carry the same credentials, so treat them like any other credential secret |

The identity is `tu-<name>@<org-id>.technicaluser.stakater`, and workspaces see it as the user `oidc:<identity>`.

Deleting the claim removes the client, the workspace access and the Vault entry. Anything that still uses the credentials stops working.

---

## Requirements

Unless noted otherwise, a missing requirement stops the technical user from becoming ready, and the claim shows no `status.vaultPath` or a `ready` of `false`.

### 1. The API is installed

The API comes from the IAM package. Check that both definitions exist on the hosting cluster:

```bash
kubectl get xrd technicalusers.iam.cloud.stakater.com xtechnicalusers.infrastructure.stakater.com
```

Both must show `ESTABLISHED` as `True`. To check that organisation users see the API, list it with an organisation project kubeconfig:

```bash
kubectl api-resources --api-group=iam.cloud.stakater.com
```

The list must include `technicalusers`.

### 2. The organisation has a secret store

The platform writes the credential bundle to the organisation's Vault. The Vault is created when the organisation is created with `parameters.bao.enabled: true` on its `Organization` claim, which is the default (see [Creating Organizations](creating-organizations.md)). Users cannot change this setting, and an organisation created without it cannot serve technical users.

Check the setting on the hosting cluster:

```bash
kubectl get organizations.infrastructure.stakater.com <org-id> -n kcp-sco-orgs \
  -o jsonpath='{.spec.parameters.bao.enabled}'
```

The output must be `true`, or empty when the default applies. The secret store also needs a Vault provider configuration named `<org-id>-bao` and a key-value mount named `stakater`, both created with the secret store.

### 3. The organisation has an identity realm

The organisation realm `<org-id>-realm` exists and the platform's Keycloak provider configuration can reach it. The default provider configuration is `keycloak-config-rhbk-public`. A different name is read from `providerConfigs.keycloak` in the `kcp-config` environment configuration.

```bash
kubectl get providerconfig.keycloak.crossplane.io keycloak-config-rhbk-public
```

### 4. The platform configuration carries the endpoints

The platform reads three values from the `kcp-config` `EnvironmentConfig`. If either of the first two is empty, the platform does not create the technical user at all, because the delivered kubeconfig would have no server or token endpoint:

| Key in `data` | Used for |
|---------------|----------|
| `kcp.externalHostName`, `kcp.externalHostPort` (default `443`) | The server address in the delivered kubeconfig |
| `cloudApi.keycloak.realmsBaseUrl` | The token endpoint `<realmsBaseUrl>/<org-id>-realm/protocol/openid-connect/token` |
| `kcp.oidc.issuerCA` | Optional. The CA the token request trusts on a platform with a private certificate authority. Leave unset when the platform certificate is publicly trusted |

```bash
kubectl get environmentconfig kcp-config -o jsonpath='{.data.kcp.externalHostName}{"\n"}{.data.cloudApi.keycloak.realmsBaseUrl}{"\n"}'
```

Both lines must be non-empty.

### 5. The workspace CA bundle exists

The delivered kubeconfig embeds the CA of the workspace endpoint. The platform reads it from the `root-merged-ca-bundle` secret, key `tls.crt`, in the namespace named by `kcp.namespace` in `kcp-config` (default `kcp-config`).

```bash
kubectl -n kcp-config get secret root-merged-ca-bundle -o jsonpath='{.data.tls\.crt}' | wc -c
```

The count must be greater than zero. This one does not block the technical user. Without the bundle the technical user becomes ready, but its kubeconfig has no CA, and the claim carries a `KcpCaReady` condition with status `False` and reason `KcpCaNotFound`.

### 6. A provider configuration exists for each target workspace

The workspace access is written through a Kubernetes provider configuration named after the target workspace's tenant: `org-<org-id>` for the organisation workspace and `org-<org-id>-<project>` for a project workspace. The tenant is the `stakater.com/tenant` label on the workspace's namespace. The platform creates these provider configurations with the organisation and the project. A project that exists without one cannot serve project-scoped technical users.

```bash
kubectl get providerconfig.kubernetes.crossplane.io org-<org-id>
```

### 7. Workspace authentication reads the `email` claim

Tokens issued to a technical user carry a fixed `email` claim and `email_verified: true`, and the workspace maps the username from the `email` claim. This is how the platform configures workspace authentication for organisation realms. A custom authentication configuration that maps a different claim makes every request from a technical user fail with `401`.

---

## Where It Goes Wrong

| What the user sees | Likely cause | Check |
|--------------------|--------------|-------|
| `status` is empty, no `vaultPath`, never ready | Requirement 4: endpoint or realms URL missing, so nothing is created | `kcp-config` values above |
| `status` has a `vaultPath` but `ready` stays `false` | Requirement 2 or 3: no Vault provider configuration `<org-id>-bao`, or the realm or Keycloak provider is unreachable | Vault and Keycloak provider configurations, then the status of the backend `XTechnicalUser` |
| Ready, but `kubectl` with the delivered kubeconfig fails on certificate trust | Requirement 5: no CA bundle, see the `KcpCaReady` condition on the claim | The `root-merged-ca-bundle` secret |
| Ready, but the token works and every request is `403` | Requirement 6 or the access tier. The workspace access role is missing or the claim's tier does not allow the request | The cluster role bindings in the target workspace |
| Ready, token request returns `401` from the workspace | Requirement 7 | The organisation's workspace authentication configuration |
| Project-scoped claim never creates anything | `scope.project` is empty, or the project does not exist | The claim's `scope` and the project |

To follow a claim to its backend resource, find the `XTechnicalUser` whose name ends in the claim name. Its name is `<tenant>-<claim-name>`:

```bash
kubectl get xtechnicalusers.infrastructure.stakater.com | grep <claim-name>
kubectl get xtechnicalusers.infrastructure.stakater.com <xtu-name> -o yaml
```

The conditions on that resource name the composed resource that is not ready.

---

## What's Next?

- [Creating Organizations](creating-organizations.md) - The organisation claim, including the secret store setting
- [Organisation Identity](keycloak-realms.md) - The organisation's realm
- [How to Create a Technical User](../../how-to-guides/user/create-technical-user.md) - The user's side
