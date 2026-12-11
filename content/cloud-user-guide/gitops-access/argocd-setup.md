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

| `access` | What it can do in the project | Enough for ArgoCD? |
| --- | --- | --- |
| `read` | View all project resources, **including Secrets** | No: it can't create or delete claims |
| `deploy` | Create, change and delete project service claims (for example virtual machines), and read Secrets | **Yes. Use this one.** |
| `admin` | `deploy`, plus ConfigMaps | Only if your apps also manage ConfigMaps |

!!! warning
    Every level, including `read`, can read all Secrets in the project.

## 2. Create the TechnicalUser

With `kubectl` configured with your organisation kubeconfig, apply:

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

```bash
kubectl apply -f technicaluser.yaml
kubectl get technicaluser argocd-frontend -o jsonpath='{.status}'
```

After about a minute the status shows:

- `vaultPath`: `stakater/technical-users/argocd-frontend`, where the credentials are stored;
- `clientId`: `tu-argocd-frontend`, its client in your organisation's IDP;
- `identity`: `tu-argocd-frontend@<org>.technicaluser.stakater`, the user name that role-based access and audit logs show.

## 3. Get the Credentials

Read the credential bundle from your organisation's Vault at the `vaultPath` above. It holds:

| Key | Use |
| --- | --- |
| `kubeconfig` | A kubeconfig for the project, with the server URL, the CA and a login command |
| `oidc_client_id` | The client ID |
| `oidc_client_secret` | The client secret. **Treat it like a password.** |
| `oidc_token_url` | The token endpoint |
| `identity` | The identity shown above |

<!-- TODO: exact command / console path for reading the bundle from Vault, and who can read it. -->

Check it works from your machine. The kubeconfig fetches a new token on every call, so it needs `sh`, `curl` and `jq`, and the client secret in `TU_CLIENT_SECRET`:

```bash
export KUBECONFIG=./argocd-frontend.kubeconfig
export TU_CLIENT_SECRET='<oidc_client_secret>'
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

The login command in the kubeconfig runs `curl` and `jq`. The standard ArgoCD image has neither. Add them to the **argocd-application-controller** and **argocd-server** containers, either with your own ArgoCD image or with an init container, following the [ArgoCD custom tooling pattern](https://argo-cd.readthedocs.io/en/stable/operator-manual/custom_tools/):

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
              chmod +x /custom-tools/jq /custom-tools/curl
          volumeMounts:
            - name: custom-tools
              mountPath: /custom-tools
      containers:
        - name: argocd-application-controller   # argocd-server for the server Deployment
          volumeMounts:
            - name: custom-tools
              mountPath: /usr/local/bin/jq
              subPath: jq
            - name: custom-tools
              mountPath: /usr/local/bin/curl
              subPath: curl
```

```bash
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

Restart the application controller, then check the connection:

```bash
kubectl -n argocd rollout restart statefulset argocd-application-controller
argocd cluster get sco-frontend    # connection state: Successful
```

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

The Application becomes `Synced` and `Healthy`, and the claim then becomes `Ready` like one created with `kubectl`. Check it as the TechnicalUser or in the console:

```bash
kubectl get virtualmachines.compute.cloud.stakater.com
```

## Removing Resources

- Delete a file from Git: with `prune: true`, ArgoCD deletes the claim and the platform removes the VM.
- Delete the Application with `argocd app delete frontend-vms --cascade`: its claims are deleted too.
- To revoke ArgoCD's access, delete the TechnicalUser. This removes its client and credentials, so the cluster Secret can no longer get a token.

<!-- TODO: confirm the error ArgoCD shows after the TechnicalUser is deleted. -->

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| TechnicalUser stays `Ready=False`, "Unready resources: vault-secret" | The organisation has no Vault | Ask your platform team to enable Vault for the organisation |
| Connecting to the project fails with `curl` or `jq` "not found" | The ArgoCD image has no `curl`/`jq` | Step 4a |
| `... is forbidden ... apis.kcp.io` when ArgoCD connects | ArgoCD lists APIs the TechnicalUser can't see | Step 4c |
| `401 Unauthorized` after a few minutes | A copied token was used instead of the login command | Use `execProviderConfig` as in step 4b |
| `failed to create service account "argocd-manager"` | `argocd cluster add` was used | Use the cluster Secret in step 4b |

---

## What's Next?

- [Flux Setup](flux-setup.md) — Connecting Flux to your project
- [Setup Terraform](../terraform-access/setup-terraform.md) — Manage project resources with Terraform
- [Setup kubectl](../kubectl-access/setup-kubectl.md) — kubectl access to your project
- [Provisioning Solutions](../solutions/provisioning-solutions.md) — Understanding SCO claim structure
