# Virtual Machine

Provisions a virtual machine using predefined OS flavours and instance types.

## API Details

| Field | Value |
|-------|-------|
| **API Group** | `compute.cloud.stakater.com` |
| **Version** | `v1` |
| **Kind** | `VirtualMachine` |
| **Scope** | Namespace-scoped |

## Spec Parameters

All parameters are nested under `spec.parameters`.

### Required

| Field | Type | Description |
|-------|------|-------------|
| `flavour` | `string` | OS image to use. See [Supported Flavours](#supported-flavours). |
| `instanceType` | `string` | VM size. See [Instance Types](#instance-types). |

### Optional

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `storageSize` | `string` | `medium` | Root disk size. Allowed: `small` (10 Gi), `medium` (30 Gi), `large` (50 Gi), `xlarge` (100 Gi) |
| `connection` | `string` | `private` | Network access type. `private` = no external address (reach it over the Mesh with `meshRoute`); `public` = LoadBalancer Service created |
| `meshRoute.enabled` | `boolean` | `false` | Advertise the VM on your organisation's Mesh, so enrolled devices can reach it on SSH (`22`), RDP (`3389`) and ICMP |
| `ports.mesh[].port` | `integer` | — | Extra TCP port that enrolled devices may reach over the Mesh, for example a database (1–65535, up to 16). Needs `meshRoute.enabled: true`. The SSH port is always available and need not be listed. The platform also creates a Mesh group `<organisation>-<project>-<name>-ports` for the virtual machine, which a [MeshPolicy](./mesh-policy.md) can name as a destination to allow one source group onto this virtual machine only. See [Connect a Machine Outside the Mesh to a Virtual Machine](../../how-to-guides/user/connect-machine-to-virtual-machine.md) |
| `sshPublicKey.data` | `string` | — | Base64-encoded (or raw) SSH public key for VM access |
| `cloudInit.userData` | `string` | — | Cloud-init `userData` script injected on first boot. Stored in the claim as plain text. Mutually exclusive with `cloudInit.secretPath` |
| `cloudInit.secretPath` | `string` | — | Path to cloud-init user data stored in your organisation's Vault, relative to your project's folder. The entry holds the user data under the property `userdata`. Requires a Vault. Mutually exclusive with `cloudInit.userData`. See [Cloud-Init from the Vault](#cloud-init-from-the-vault) |
| `peers` | `array` | — | Workloads in this project allowed to reach the VM, each on its own ports. Needs a project with `network.mode: native`. See [Peers](#peers) |

### Peers

Each entry in `spec.parameters.peers` lets one workload in the same project reach the VM. All other traffic to the VM stays blocked. `WindowsVirtualMachine` takes the same field. You can list up to 16 peers.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `kind` | `string` | `OpenShiftCluster` | Kind of workload. `OpenShiftCluster` admits workloads running on one of this project's OpenShift clusters |
| `name` | `string` | — | Name of the workload, for example the OpenShift cluster's name. Required |
| `ports` | `array` | — | Ports on the VM the peer may reach. Required, 1 to 16 entries |
| `ports[].port` | `integer` | — | Port on the VM the peer may reach (1–65535) |
| `ports[].protocol` | `string` | `TCP` | `TCP` or `UDP` |

Each peer reports its state in `status.peering.peers`:

| State | Meaning |
|-------|---------|
| `Ready` | The peer can reach the VM on its ports |
| `Pending` | Being set up, or the named workload does not exist yet |
| `Rejected` | Not allowed: the workload is in another project, or the VM's project is not in `native` mode. `message` says which |

### Cloud-Init from the Vault

`cloudInit.secretPath` names an entry in your project's folder of your organisation's [Vault](./vault.md#project-access). The platform reads the user data from it, so the user data never appears in the claim.

- The path is relative to your project's folder: `linux/web` reads `stakater/projects/<organisation>-<project>/linux/web`. `status.cloudInit.secretPath` shows the full path.
- The entry holds the whole cloud-init file as plain text under the property `userdata`.
- Each segment of the path starts with an ASCII letter or a digit and may contain ASCII letters, digits, `.`, `_` and `-`. Segments are separated by `/`. The path cannot start or end with `/`, no segment can be empty, and no segment can be a single dot or a double dot. The path can be at most 256 characters. A claim with any other path is rejected.
- The VM does not start until the user data has loaded. If the entry is stored after the claim is applied, the VM starts by itself.
- If the entry is removed after it loaded, the VM keeps the user data it loaded, and the claim reports not ready until the entry can be read again. Keep the entry for as long as the claim exists.

`status.cloudInit` reports the state. [Provision a Virtual Machine](../../how-to-guides/user/provision-virtual-machine.md#keep-the-user-data-in-your-vault) walks through the steps and lists the messages.

## Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `status.vm.printableStatus` | `string` | Human-readable VM status (e.g., `Running`, `Stopped`, `Provisioning`) |
| `status.vm.ready` | `boolean` | Whether the VM is running and ready |
| `status.vm.created` | `boolean` | Whether the VM has been created in the cluster |
| `status.vm.cpuCores` | `integer` | Number of CPU cores |
| `status.vm.memory` | `string` | Memory size (e.g., `4Gi`) |
| `status.vm.internalIP` | `string` | Address of the virtual machine inside the platform, the one Mesh peers use to reach it. Shown once it is assigned |
| `status.vm.serviceIP` | `string` | LoadBalancer IP address (if `connection: public`) |
| `status.vm.serviceHostname` | `string` | LoadBalancer hostname (if `connection: public`) |
| `status.vm.servicePort` | `integer` | SSH port the LoadBalancer listens on (if `connection: public`) |
| `status.vm.conditions` | `array` | Conditions representing the VM state |
| `status.cloudInit.source` | `string` | Where the user data comes from (`openbao`). `status.cloudInit` is present only when `cloudInit.secretPath` is set |
| `status.cloudInit.secretStore` | `string` | Your organisation's Vault, as the platform's secret store names it |
| `status.cloudInit.secretPath` | `string` | Full Vault path the platform reads. The user data is that entry's `userdata` property |
| `status.cloudInit.ready` | `boolean` | `true` when the last read of the user data succeeded |
| `status.cloudInit.message` | `string` | State of the user data in plain words, for example why it did not load |
| `status.peering.address` | `string` | Address peers use to reach the VM, on the ports granted to them. It stays the same when the VM restarts or moves |
| `status.peering.peers` | `array` | `kind`, `name`, `state` and `message` for each peer (see [Peers](#peers)) |

!!! note
    Always take the SSH port from `status.vm.servicePort` rather than assuming `22`.
    New public VMs are exposed on port `22`, but VMs created before that became the
    default are still exposed on port `22000`.

## Supported Flavours

| Value | OS |
|-------|----|
| `rhel7` | Red Hat Enterprise Linux 7 |
| `rhel8` | Red Hat Enterprise Linux 8 |
| `rhel9` | Red Hat Enterprise Linux 9 |
| `rhel10` | Red Hat Enterprise Linux 10 |
| `fedora` | Fedora |
| `centos-stream9` | CentOS Stream 9 |
| `centos-stream10` | CentOS Stream 10 |

## Instance Types

| Instance Type | Profile |
|---------------|---------|
| `o1.nano` | General purpose — `nano` |
| `o1.micro` | General purpose — `micro` |
| `o1.small` | General purpose — `small` |
| `o1.medium` | General purpose — `medium` |
| `o1.large` | General purpose — `large` |
| `o1.xlarge` | General purpose — `xlarge` |
| `o1.2xlarge` | General purpose — `2xlarge` |
| `o1.4xlarge` | General purpose — `4xlarge` |
| `o1.8xlarge` | General purpose — `8xlarge` |
| `cx1.medium` | Compute optimised — `medium` |
| `cx1.large` | Compute optimised — `large` |
| `cx1.xlarge` | Compute optimised — `xlarge` |
| `cx1.2xlarge` | Compute optimised — `2xlarge` |
| `cx1.4xlarge` | Compute optimised — `4xlarge` |
| `cx1.8xlarge` | Compute optimised — `8xlarge` |
| `m1.large` | Memory optimised — `large` |
| `m1.xlarge` | Memory optimised — `xlarge` |
| `m1.2xlarge` | Memory optimised — `2xlarge` |
| `m1.4xlarge` | Memory optimised — `4xlarge` |
| `m1.8xlarge` | Memory optimised — `8xlarge` |
| `n1.medium` | Network optimised — `medium` |
| `n1.large` | Network optimised — `large` |
| `n1.xlarge` | Network optimised — `xlarge` |
| `n1.2xlarge` | Network optimised — `2xlarge` |
| `n1.4xlarge` | Network optimised — `4xlarge` |
| `n1.8xlarge` | Network optimised — `8xlarge` |
| `rt1.micro` | Real-time — `micro` |
| `rt1.small` | Real-time — `small` |
| `rt1.medium` | Real-time — `medium` |
| `rt1.large` | Real-time — `large` |
| `rt1.xlarge` | Real-time — `xlarge` |
| `rt1.2xlarge` | Real-time — `2xlarge` |
| `rt1.4xlarge` | Real-time — `4xlarge` |
| `rt1.8xlarge` | Real-time — `8xlarge` |
| `u1.nano` | Ultra — `nano` |
| `u1.micro` | Ultra — `micro` |
| `u1.small` | Ultra — `small` |
| `u1.medium` | Ultra — `medium` |
| `u1.2xmedium` | Ultra — `2xmedium` |
| `u1.large` | Ultra — `large` |
| `u1.xlarge` | Ultra — `xlarge` |
| `u1.2xlarge` | Ultra — `2xlarge` |
| `u1.4xlarge` | Ultra — `4xlarge` |
| `u1.8xlarge` | Ultra — `8xlarge` |

## Examples

### Minimal

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: my-vm
spec:
  parameters:
    flavour: rhel9
    instanceType: o1.small
```

### Private VM with SSH Key

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: my-vm
spec:
  parameters:
    flavour: rhel9
    instanceType: o1.medium
    storageSize: medium
    connection: private
    sshPublicKey:
      data: <base64-encoded-ssh-public-key>
```

### Public VM with Cloud-Init

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: my-vm
spec:
  parameters:
    flavour: rhel10
    instanceType: o1.medium
    storageSize: large
    connection: public
    sshPublicKey:
      data: <base64-encoded-ssh-public-key>
    cloudInit:
      userData: |
        #cloud-config
        packages:
          - git
          - curl
```

### VM with Cloud-Init from the Vault

The user data is stored in the project's Vault folder at `linux/web`, under the property `userdata`.

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: my-vm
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

### VM Reachable from an OpenShift Cluster

The project must use `network.mode: native`. Workloads on the `app-cluster` OpenShift cluster can reach PostgreSQL on port 5432; nothing else can.

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: db-vm
spec:
  parameters:
    flavour: rhel9
    instanceType: o1.medium
    connection: private
    peers:
      - kind: OpenShiftCluster
        name: app-cluster
        ports:
          - port: 5432
```

## How-to Guides

- [Provision a Virtual Machine](../../how-to-guides/user/provision-virtual-machine.md)
- [Connect an OpenShift Cluster to a Virtual Machine](../../how-to-guides/user/connect-openshift-cluster-to-virtual-machine.md)
