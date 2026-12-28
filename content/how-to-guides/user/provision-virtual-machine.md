# How to Provision a Virtual Machine

Learn how to provision a virtual machine in your project. The examples below match the `demo-virtual-machine` shown in the console screenshots.

Emma, a developer at ACME Corp, needs a Linux virtual machine for her development environment. She can provision a VM with a chosen OS, instance size, and network connectivity in minutes.

## Prerequisites

- A [Project](create-project.md) already created
- The `virtualmachine.compute.cloud.stakater.com` API available
- `kubectl` configured with your project kubeconfig
- An SSH public key for VM access

## In the Console

Virtual machines are under **Compute** in the sidebar. The create form opens in **Standard** mode and asks for the same things the minimal claim below does: a name, a flavour and an instance type.

![The Create Virtual Machine form in Standard mode]({{ screenshot: vm-create-standard }})

**Advanced** reveals the rest of the claim further down the form: storage size, the connection mode, the SSH public key and the cloud-init script.

![The lower part of the create form in Advanced mode, showing the connection mode, SSH key and cloud-init fields]({{ screenshot: vm-create-advanced }})

## Cloud VM

### Step 1: Prepare Your SSH Key

Encode your SSH public key as base64:

```bash
cat ~/.ssh/id_ed25519.pub | base64 -w 0
```

Copy the output — you will use it in the `sshPublicKey.data` field.

### Step 2: Define a Minimal VM Claim

Create a file named `vm.yaml` with the required parameters:

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: demo-virtual-machine
spec:
  parameters:
    flavour: fedora
    instanceType: u1.micro
```

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `parameters.flavour` | OS image to use (see [Supported Flavours](#supported-flavours)) |
| `parameters.instanceType` | VM size (see [Instance Types](#instance-types)) |

### Optional Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `parameters.storageSize` | `medium` (30 Gi) | Storage size: `small` (10 Gi), `medium` (30 Gi), `large` (50 Gi), `xlarge` (100 Gi) |
| `parameters.connection` | `private` | Network access: `private` (no external IP) or `public` (LoadBalancer Service) |
| `parameters.sshPublicKey.data` | — | Base64-encoded SSH public key for VM access |
| `parameters.cloudInit.userData` | — | Cloud-init `userData` script injected into the VM. Stored in the claim as plain text |
| `parameters.cloudInit.secretPath` | — | Path to cloud-init user data stored in your organisation's Vault, under your project's folder (requires a Vault). See [Keep the User Data in Your Vault](#keep-the-user-data-in-your-vault) |

`cloudInit.userData` and `cloudInit.secretPath` are mutually exclusive.

### Step 3: Add SSH Key and Network Options

A more complete example with SSH access and private networking:

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: demo-virtual-machine
spec:
  parameters:
    flavour: rhel9
    instanceType: o1.small
    storageSize: medium
    connection: private
    sshPublicKey:
      data: <base64-encoded-ssh-public-key>
```

To make the VM publicly accessible via a LoadBalancer:

```yaml
spec:
  parameters:
    flavour: rhel10
    instanceType: o1.small
    storageSize: medium
    connection: public
    sshPublicKey:
      data: <base64-encoded-ssh-public-key>
```

### Step 4: Cloud-Init Customisation (Optional)

Use `cloudInit.userData` to run scripts on first boot:

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: demo-virtual-machine
spec:
  parameters:
    flavour: rhel9
    instanceType: o1.medium
    connection: private
    sshPublicKey:
      data: <base64-encoded-ssh-public-key>
    cloudInit:
      userData: |
        #cloud-config
        packages:
          - git
          - curl
          - vim
        runcmd:
          - systemctl enable --now sshd
```

!!! warning
    Anything you put in `cloudInit.userData` is stored in the claim and is **readable by anyone who can read the claim**. If the user data holds a password, a token or a private key, store it in your Vault and use `cloudInit.secretPath` instead. See [Keep the User Data in Your Vault](#keep-the-user-data-in-your-vault).

#### Keep the User Data in Your Vault

Use this route whenever the user data holds a password, a token or a key. The user data lives in your project's folder in the Vault, and the claim names only its location. It never appears in the claim.

**Where it goes.** The claim's `cloudInit.secretPath` is always **relative to your project folder**:

| You write in the claim | The platform reads |
|------------------------|--------------------|
| `secretPath: linux/web` | `stakater/projects/acme-my-project/linux/web` |

- The mount is `stakater` and the project folder is `projects/<organisation>-<project>`. The project page shows it as the **Vault folder**.
- The entry must have a property named exactly `userdata`. Its value is the whole cloud-init file as **plain text**, not base64. An entry without that property makes the claim report that the user data did not load.
- Each segment of a path starts with an ASCII letter or a digit and may contain ASCII letters, digits, `.`, `_` and `-`. Segments are separated by `/`. A path cannot start or end with `/`, no segment can be empty, and no segment can be a single dot or a double dot. A path can be at most 256 characters. A claim with any other path is rejected, so a path outside your project folder cannot be named.
- `cloudInit.secretPath` and `cloudInit.userData` are mutually exclusive. A claim that sets both is rejected.
- This route requires a Vault on your organisation.

**1. Prepare the cloud-init file.** Save it as `cloud-init.yaml`. It starts with `#cloud-config`, as inline user data does:

```yaml
#cloud-config
write_files:
  - path: /etc/myapp/api-token
    permissions: "0600"
    content: |
      <your-api-token>
runcmd:
  - systemctl enable --now sshd
```

**2. Sign in to the Vault** with a project role that can write, as described in [Access Your Organisation's Vault](access-vault.md). A read-only role cannot create the entry. Your project lists the roles that apply to you; the name of a read-write role ends in `-rw` or `-rw-users`:

```bash
kubectl get project my-project -o jsonpath='{.status.openbao.roles}'
```

**3. Store the file** at `projects/acme-my-project/linux/web` with the key `userdata`.

**Web UI:** open **Secrets engines** → `stakater` → **Create secret**. Set **Path for this secret** to `projects/acme-my-project/linux/web`, add the key `userdata`, paste the whole file as the value, and save. If your project page shows an **Add a secret** link, it opens this form with the project folder already filled in.

**CLI:**

```bash
export BAO_ADDR=https://bao.acme.mesh.example.com
bao login -method=oidc role=acme-my-project-rw
bao kv put -mount=stakater projects/acme-my-project/linux/web userdata=@cloud-init.yaml
```

Use the role your project listed in place of `acme-my-project-rw`.

Then read the entry back and compare it with your file. cloud-init needs the line breaks and the indentation exactly as you wrote them:

```bash
bao kv get -mount=stakater -field=userdata projects/acme-my-project/linux/web
```

**4. Point the claim at it.** Remove any `cloudInit.userData`.

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: demo-virtual-machine
spec:
  parameters:
    flavour: fedora
    instanceType: o1.small
    connection: private
    sshPublicKey:
      data: <base64-encoded-ssh-public-key>
    cloudInit:
      secretPath: linux/web
```

**5. Check that it loaded.** After you [apply the claim](#step-5-apply-the-claim), its status reports where the user data came from and whether it arrived:

```bash
kubectl get virtualmachine demo-virtual-machine -o jsonpath='{.status.cloudInit}'
```

```text
{"message":"User data loaded…","ready":true,"secretPath":"stakater/projects/acme-my-project/linux/web","secretStore":"acme-bao","source":"openbao"}
```

The messages name the Vault by its product name, OpenBao. They are shortened here:

| `message` | Meaning |
|-----------|---------|
| `User data loaded…` | The user data arrived and the VM starts with it |
| `Waiting for your project to resolve` | The claim has only just been applied; check again shortly |
| `Loading the user data…` | Still being copied; check again shortly |
| `Not loaded: the user data could not be read…` | The Vault entry could not be read, most often because it does not exist yet, the `userdata` property is missing or the path is wrong. The VM does not start until it loads |
| `Not refreshed: the user data can no longer be read…` | The user data loaded earlier, and the entry has since been removed or can no longer be read. The VM keeps the user data it loaded, and the claim shows `READY` as `False` until the entry can be read again |
| `Not loaded: … OpenBao is not available…` | Your organisation's Vault is turned off, or it is still starting. The VM does not start in this state. Ask your platform administrator to enable the Vault, or supply the user data inline with `cloudInit.userData` |

!!! note
    The VM waits for its user data: it does not start without it, and the claim shows `READY` as `False` while it waits. If the entry is not in the Vault yet when you apply the claim, store it then. The platform keeps trying to read it, and the VM starts by itself, with no change to the claim.

!!! note
    cloud-init reads the user data when the VM starts for the first time. The platform refreshes its copy hourly, but do not rely on a later edit reaching a VM that has already booted. Use the updated entry for new VMs.

!!! note
    Right after you apply the claim, the status can show `Waiting for your project to resolve` or the `OpenBao is not available` message for a moment, even when your Vault is fine. Check again after a minute before you act on it.

!!! note
    Keep the entry in the Vault for as long as the claim exists. If you remove it after the VM has booted, the VM keeps running with the user data it loaded, but the claim stays not ready until the entry is back.

### Step 5: Apply the Claim

```bash
kubectl apply -f vm.yaml
```

### Step 6: Monitor the VM

Check the VM status:

```bash
kubectl get virtualmachine demo-virtual-machine
```

Wait for the VM to reach `Running` status:

```text
NAME                   READY   SYNCED   PRINTABLE-STATUS   AGE
demo-virtual-machine   True    True     Running            3m
```

The list in the console shows the same status:

![The Virtual Machines list in the console, with a running VM]({{ screenshot: vm-list }})

The VM's detail page shows the VM status, resources and connection mode. A `public` VM shows its address here. A `private` VM is reached over your organisation's mesh, and only the address differs: enrol as described in [Create a Mesh](create-mesh.md), then SSH to the VM's mesh address.

![A Virtual Machine detail page, showing the status, resources and connection mode]({{ screenshot: vm-detail }})

Retrieve the VM's connection details (for `public` VMs) — the address **and** the
SSH port, which the platform reports on the claim:

```bash
kubectl get virtualmachine demo-virtual-machine \
  -o jsonpath='{.status.vm.serviceIP}{"\n"}{.status.vm.serviceHostname}{"\n"}{.status.vm.servicePort}{"\n"}'
```

SSH into the VM on the port that command reported:

```bash
ssh -i ~/.ssh/my-key -p <servicePort> cloud-user@<vm-hostname-or-ip>
```

!!! note
    Do not assume port `22`. New public VMs are exposed on `22`, but VMs created
    before that became the default are exposed on `22000`. `status.vm.servicePort`
    always reports the port the VM's LoadBalancer is really listening on.

### Supported Flavours

| Flavour | Description |
|---------|-------------|
| `rhel7` | Red Hat Enterprise Linux 7 |
| `rhel8` | Red Hat Enterprise Linux 8 |
| `rhel9` | Red Hat Enterprise Linux 9 |
| `rhel10` | Red Hat Enterprise Linux 10 |
| `fedora` | Fedora |
| `centos-stream9` | CentOS Stream 9 |
| `centos-stream10` | CentOS Stream 10 |

### Instance Types

Common instance types (contact your administrator for the full list):

| Instance Type | Profile |
|---------------|---------|
| `o1.nano` | Minimal resources |
| `o1.micro` | Very small |
| `o1.small` | Small general purpose |
| `o1.medium` | Medium general purpose |
| `o1.large` | Large general purpose |
| `o1.xlarge` | Extra large general purpose |
| `cx1.medium` | Compute optimised medium |
| `m1.medium` | Memory optimised medium |

## What's Next?

- [Create a Project](create-project.md) - Create the project where VMs are deployed
- [Create an IAM User](create-iam-user.md) - Add users who need VM access
- [Provision a Windows Virtual Machine](provision-windows-virtual-machine.md) - Provision a Windows VM and connect with Remote Desktop
- [Provision an OpenShift Cluster](provision-openshift-cluster.md) - Provision an OpenShift cluster
