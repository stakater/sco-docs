# ArgoCD Setup

ArgoCD can deploy SCO claims, such as virtual machines, from Git. It connects to your project through a **TechnicalUser**: an automation identity with its own client credentials, scoped to one project.

This page shows how to:

1. create a TechnicalUser for your project;
1. register the project in ArgoCD with a declarative cluster Secret;
1. sync and delete claims through an ArgoCD Application.

!!! note "Before you start"
    - You need to be an **organisation administrator** to create a TechnicalUser.
    - Your organisation needs **Vault** enabled. The TechnicalUser's credentials are delivered there, and without it the TechnicalUser never becomes Ready.
    - You need ArgoCD (tested with v3.1), and permission to change its configuration (`argocd-cm`) and its controller pods.

---

## Why Not `argocd cluster add`

`argocd cluster add` does not work with SCO projects. It tries to create a service account and cluster-wide roles in the target and to read a token for them, and no project identity is allowed to do that. Use the declarative cluster Secret in step 4 instead.

Your own project kubeconfig is not suitable either: it logs in as you, through a browser.

---

## 1. Choose an Access Level

Use `access: deploy`. It can create, change and delete the project's services, which is what ArgoCD needs. `read` can't create claims, and `admin` is only needed if your apps also manage `ConfigMap` objects.

!!! warning
    Every level, including `read`, can read all Secrets in the project.

## 2. Create the TechnicalUser

Save this as `technicaluser.yaml`, with your own project name:

```yaml
apiVersion: iam.cloud.stakater.com/v1
kind: TechnicalUser
metadata:
  name: argocd-frontend
spec:
  parameters:
    description: "ArgoCD -> project frontend"
    access: deploy
    scope:
      workspace: project
      project: frontend
```

Apply it with your organisation kubeconfig, then read its status:

```bash
kubectl apply -f technicaluser.yaml
kubectl get technicaluser argocd-frontend -o jsonpath='{.status}'
```

Continue when the status shows `"ready":true`. Its `vaultPath` is where the credentials are: `stakater/technical-users/argocd-frontend`. If it stays on `Resources are being provisioned.`, see [Troubleshooting](#troubleshooting).

<!-- TODO: once #141 is merged, link to how-to-guides/user/create-technical-user.md here for all parameters, access levels and status fields. -->

## 3. Get the Credentials

As an organisation administrator:

1. Open your organisation's Vault in a browser. Choose method **OIDC**, type `org-admins` in **Role**, and sign in.
1. Open the `stakater` secrets engine, then `technical-users/argocd-frontend`. The entry can appear a few minutes after the TechnicalUser shows `"ready":true`. If it isn't there yet, wait a minute and try again.
1. Save the value of `kubeconfig` to a file named `argocd-frontend.kubeconfig`.
1. Copy the value of `oidc_client_secret`. **Treat it like a password.**

To use the command line instead, see [Organisation folder](../../api-reference/public-apis/vault.md#organisation-folder) for how to sign in.

Check that the credentials work. Your machine needs `curl` and `jq`:

```bash
export KUBECONFIG=./argocd-frontend.kubeconfig
read -rs TU_CLIENT_SECRET && export TU_CLIENT_SECRET    # paste oidc_client_secret, then press Enter
kubectl auth whoami
# oidc:tu-argocd-frontend@<org>.technicaluser.stakater
kubectl auth can-i create virtualmachines.compute.cloud.stakater.com
# yes
```

!!! info "Tokens are short-lived"
    Each token lasts 5 minutes and there is no refresh token. Don't copy a token into ArgoCD: it stops working after 5 minutes. ArgoCD has to run the login command itself, as in step 4.

---

## 4. Register the Project in ArgoCD

### 4a. Add `curl` and `jq` to ArgoCD

The login command in the kubeconfig runs `curl` and `jq`. The standard ArgoCD image has neither. Add them to the `argocd-application-controller` and `argocd-server` containers, either with your own ArgoCD image or with an init container, following the [ArgoCD custom tooling pattern](https://argo-cd.readthedocs.io/en/stable/operator-manual/custom_tools/).

**On OpenShift GitOps you can skip this step.** Its image has `curl` and `sed`, but no `jq`. Instead of adding tools, use a login command that reads the token with `sed`. In step 4b, use this as the second element of `args`:

```json
"r=$(curl -sS --fail --data grant_type=client_credentials --data client_id=\"$TU_CLIENT_ID\" --data-urlencode client_secret=\"$TU_CLIENT_SECRET\" \"$TU_TOKEN_URL\") && t=$(printf '%s' \"$r\" | sed -n 's/.*\"access_token\":\"\\([^\"]*\\)\".*/\\1/p') && [ -n \"$t\" ] && printf '{\"apiVersion\":\"client.authentication.k8s.io/v1beta1\",\"kind\":\"ExecCredential\",\"status\":{\"token\":\"%s\"}}' \"$t\""
```

And set three variables in `env`, from the bundle's `oidc_client_id`, `oidc_client_secret` and `oidc_token_url`:

```json
"env": {"TU_CLIENT_ID": "<oidc_client_id>", "TU_CLIENT_SECRET": "<oidc_client_secret>", "TU_TOKEN_URL": "<oidc_token_url>"}
```

On other ArgoCD images, for the init container, save this as `tools-controller.yaml`. It downloads the tools for `amd64` nodes and checks their SHA-256 checksums, so the pod doesn't start if a download was changed. If your cluster can't reach GitHub, build the tools into your own image instead.

```yaml
spec:
  template:
    spec:
      volumes:
        - name: custom-tools
          emptyDir: {}
      initContainers:
        - name: download-tools
          image: docker.io/library/alpine:3.20
          command: [sh, -c]
          args:
            - >-
              wget -qO /custom-tools/jq https://github.com/jqlang/jq/releases/download/jq-1.7.1/jq-linux-amd64 &&
              wget -qO /custom-tools/curl https://github.com/moparisthebest/static-curl/releases/download/v8.11.0/curl-amd64 &&
              echo "5942c9b0934e510ee61eb3e30273f1b3fe2590df93933a93d7c58b81d19c8ff5  /custom-tools/jq" | sha256sum -c - &&
              echo "d18aa1f4e03b50b649491ca2c401cd8c5e89e72be91ff758952ad2ab5a83135d  /custom-tools/curl" | sha256sum -c - &&
              chmod +x /custom-tools/jq /custom-tools/curl
          volumeMounts:
            - name: custom-tools
              mountPath: /custom-tools
      containers:
        - name: argocd-application-controller
          volumeMounts:
            - name: custom-tools
              mountPath: /usr/local/bin/jq
              subPath: jq
            - name: custom-tools
              mountPath: /usr/local/bin/curl
              subPath: curl
```

The server needs the same patch with a different container name. Create `tools-server.yaml` from the first file, then apply both:

```bash
sed 's/name: argocd-application-controller/name: argocd-server/' tools-controller.yaml > tools-server.yaml
kubectl -n argocd patch statefulset argocd-application-controller --type strategic --patch-file tools-controller.yaml
kubectl -n argocd patch deployment argocd-server --type strategic --patch-file tools-server.yaml
```

### 4b. Create the cluster Secret

Fill this in from the bundle's `kubeconfig` and `oidc_client_secret`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: sco-frontend
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: cluster
type: Opaque
stringData:
  name: sco-frontend
  # the kubeconfig's clusters[0].cluster.server
  server: <project server URL>
  # ArgoCD only manages project resources, nothing cluster-wide
  namespaces: default
  clusterResources: "false"
  config: |
    {
      "tlsClientConfig": {
        "caData": "<kubeconfig: clusters[0].cluster.certificate-authority-data>"
      },
      "execProviderConfig": {
        "apiVersion": "client.authentication.k8s.io/v1beta1",
        "command": "sh",
        "args": ["-c", "<kubeconfig: users[0].user.exec.args[1], copied unchanged>"],
        "env": {"TU_CLIENT_SECRET": "<oidc_client_secret>"}
      }
    }
```

This Secret holds the client secret. Don't commit it to Git as plain text; create it from your secret store (for example with External Secrets or Sealed Secrets).

### 4c. Tell ArgoCD Which APIs to Watch

ArgoCD normally lists every API it discovers on a cluster. The TechnicalUser may only see your project's SCO services, so without a limit the connection fails with an error like:

```text
failed to load initial state of resource APIResourceSchema.apis.kcp.io: ... is forbidden: User "oidc:tu-argocd-frontend@..."
```

Add a `resource.inclusions` entry for the project to `argocd-cm`. Keep an entry for every other cluster ArgoCD manages, because once `resource.inclusions` is set, anything not listed is ignored:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  resource.inclusions: |
    - apiGroups: ["*.cloud.stakater.com"]
      kinds: ["*"]
      clusters: ["<project server URL>"]
    - apiGroups: ["*"]
      kinds: ["*"]
      clusters: ["https://kubernetes.default.svc"]   # and any other clusters ArgoCD manages
```

If you chose `admin` access so that your apps can manage `ConfigMap` objects, add them to the list too. Otherwise ArgoCD ignores them and those apps can't sync:

```yaml
    - apiGroups: [""]
      kinds: ["ConfigMap"]
      clusters: ["<project server URL>"]
```

!!! tip "Use a separate ArgoCD instance"
    Because `resource.inclusions` applies to the whole instance, consider running a separate ArgoCD instance only for SCO projects. Its `resource.inclusions` then lists only SCO services, and the configuration of your main instance stays as it is.

Then restart the application controller:

```bash
kubectl -n argocd rollout restart statefulset argocd-application-controller
```

The cluster shows `Unknown` in ArgoCD for now. ArgoCD only checks the connection once an Application uses the cluster, so you check it in step 6.

---

## 5. Keep Your Claims in Git

SCO claims are ordinary Kubernetes YAML. For example:

```yaml
# vm/virtual-machine.yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: app-vm
spec:
  parameters:
    flavour: rhel9
    instanceType: o1.large
    connection: private
    sshPublicKey:
      data: <base64-encoded OpenSSH public key>
```

`sshPublicKey.data` is the OpenSSH public key, base64-encoded on a single line.

## 6. Create the Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: frontend-vms
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # deleting the app deletes its claims
spec:
  project: default
  source:
    repoURL: https://git.example.com/acme/sco-apps.git
    targetRevision: main
    path: vm
  destination:
    name: sco-frontend      # the cluster Secret from step 4b
    namespace: default
  syncPolicy:
    automated:
      prune: true
```

When the Application is `Synced`, check the connection:

```bash
argocd cluster get sco-frontend    # connection state: Successful
```

Then check the claim, as the TechnicalUser or in the console:

```bash
kubectl get virtualmachines.compute.cloud.stakater.com
```

The VM is ready when the claim shows `READY` as `True`.

!!! warning "`Healthy` doesn't mean the VM is ready"
    ArgoCD has no health check for SCO claims, so the Application shows `Healthy` as soon as the claim is created, while the VM is still being set up. Always check the claim's `READY` column.

## Removing Resources

- Delete a file from Git: with `prune: true`, ArgoCD deletes the claim and the platform removes the VM.
- Delete the Application with `argocd app delete frontend-vms --cascade`: its claims are deleted too.
- To revoke ArgoCD's access, delete the TechnicalUser. This removes its client and credentials, so the cluster Secret can no longer get a token. If you also want its claims removed, delete the Application first, because ArgoCD can't delete them afterwards.

!!! warning "ArgoCD can stay green after you revoke access"
    After the TechnicalUser is deleted, ArgoCD can keep showing the cluster as `Successful` and the Application as `Healthy`. The access is gone: the next sync fails with `Unauthorized`. Delete the cluster Secret as well, so that ArgoCD stops using it.

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| TechnicalUser never becomes Ready and only shows `Resources are being provisioned.` | The organisation may have no Vault. The status doesn't name the cause | Ask your platform team to check that Vault is enabled for the organisation |
| Connecting to the project fails with `curl` or `jq` "not found" | The ArgoCD image has no `curl`/`jq` | Step 4a |
| `... is forbidden ... apis.kcp.io` when ArgoCD connects | ArgoCD lists APIs the TechnicalUser can't see | Step 4c |
| Sync fails with `failed to discover server resources ... Unauthorized` | The TechnicalUser was deleted | Create a new TechnicalUser and update the cluster Secret |
| `401 Unauthorized` after a few minutes | A copied token was used instead of the login command | Use `execProviderConfig` as in step 4b |
| `failed to create service account "argocd-manager"` | `argocd cluster add` was used | Use the cluster Secret in step 4b |

---

## What's Next?

- [Flux Setup](flux-setup.md) — Connecting Flux to your project
- [Setup Terraform](../terraform-access/setup-terraform.md) — Manage project resources with Terraform
- [Setup kubectl](../kubectl-access/setup-kubectl.md) — kubectl access to your project
- [Provisioning Solutions](../solutions/provisioning-solutions.md) — Understanding SCO claim structure
