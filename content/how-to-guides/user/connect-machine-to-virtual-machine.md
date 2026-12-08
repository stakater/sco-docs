# How to Connect a Machine Outside the Mesh to a Virtual Machine

Learn how to let a machine that runs outside your platform, such as a server in another cloud, reach one port of a virtual machine over your organisation's Mesh. No public address is needed on the virtual machine.

Emma, a developer at ACME Corp, runs a database on a virtual machine in the `qa` project. An application server in another cloud must reach the database on port `50005`, and nothing else on that virtual machine. Emma lists the port on the virtual machine, enrols the application server on the Mesh with a setup key, and grants that one machine group access to that one virtual machine.

## Prerequisites

- A [Mesh](create-mesh.md) in your organisation, already Ready
- A [Project](create-project.md) and a virtual machine in it. See [Provision a Virtual Machine](provision-virtual-machine.md)
- The `machineaccess.mesh.cloud.stakater.com` and `meshpolicy.mesh.cloud.stakater.com` APIs available
- `kubectl` configured with your project kubeconfig
- The [NetBird client](https://docs.netbird.io/how-to/installation) on the machine you want to connect
- Access to your organisation's [Vault](access-vault.md), to read the setup key

## How Access Is Decided

Three things together decide whether a connection works:

| Piece | What it does | Where you set it |
|-------|--------------|------------------|
| `ports.mesh` on the virtual machine | Opens one extra TCP port to the Mesh and creates a group for that virtual machine alone | The virtual machine claim |
| `MachineAccess` | Creates the machine group and the setup key the machine enrols with | Step 2 |
| `MeshPolicy` | Lets the machine group reach the virtual machine's group on that port | Step 4 |

Everything else stays blocked. In the Mesh, a machine reaches only what a policy allows, and the policy names the port.

## Step 1: Open the Port on the Virtual Machine

Turn on `meshRoute` and list the port under `ports.mesh`. The claim works in every project network mode.

```yaml
apiVersion: compute.cloud.stakater.com/v1
kind: VirtualMachine
metadata:
  name: db
spec:
  parameters:
    meshRoute:
      enabled: true
    ports:
      mesh:
        - port: 50005
```

When the virtual machine is Ready, the platform has created a Mesh group for it named `<organisation>-<project>-<virtual machine name>-ports`. In this example, with the organisation `acme` and the project `qa`, the group is `acme-qa-db-ports`. You use that name in Step 4. A `WindowsVirtualMachine` takes the same fields.

!!! note
    Opening a port on the Mesh does not start anything inside the virtual machine. The service must listen on the port in the guest.

## Step 2: Create the MachineAccess

```yaml
apiVersion: mesh.cloud.stakater.com/v1
kind: MachineAccess
metadata:
  name: app-server
spec:
  parameters:
    name: app-server
    ephemeral: false
```

Leave `services` empty. The machine gets no access to platform services, and Step 4 grants the one thing it needs. `ephemeral: false` keeps the machine on the Mesh when it disconnects. Keep the default `true` for short-lived machines such as CI runners.

Apply it and wait until it is Ready:

```bash
kubectl apply -f machine-access.yaml
kubectl get machineaccess app-server
```

The platform creates the machine group `app-server-machines`.

## Step 3: Read the Setup Key and Enrol the Machine

The platform stores the setup key in your organisation's Vault, in your project's folder, and reports the path in the claim status:

```bash
kubectl get machineaccess app-server -o jsonpath='{.status.setupKey.secretPath}'
```

The path is `projects/<organisation>-<project>/machine-access/app-server` under the `stakater` mount, and the key is in the property `setup-key`. Sign in as described in [Access Your Organisation's Vault](access-vault.md) with a role of the project, then read it:

```bash
bao kv get -mount=stakater -field=setup-key projects/acme-qa/machine-access/app-server
```

Treat the key like a password. Anyone who holds it can enrol a machine into the machine group while the key is valid.

Get the management URL of the Mesh from `status.mesh.mgmtURL` of the [Mesh](../../api-reference/public-apis/mesh.md) claim, or ask your organisation administrator for it.

On the machine, install the NetBird client and enrol it:

```bash
netbird up --management-url <management URL> --setup-key <setup key>
```

The machine joins the Mesh and appears in the machine group `app-server-machines`. It receives the route to the virtual machine, and nothing else yet.

## Step 4: Allow the Machine Group to Reach the Virtual Machine

Create a [MeshPolicy](../../api-reference/public-apis/mesh-policy.md) from the machine group to the virtual machine's group, limited to the port:

```yaml
apiVersion: mesh.cloud.stakater.com/v1
kind: MeshPolicy
metadata:
  name: app-server-to-db
spec:
  parameters:
    name: app-server-to-db
    rules:
      - name: db-port
        protocol: tcp
        ports:
          - "50005"
        bidirectional: false
        sourceGroupNames:
          - app-server-machines
        destinationGroupNames:
          - acme-qa-db-ports
```

```bash
kubectl apply -f mesh-policy.yaml
kubectl get meshpolicy app-server-to-db
```

To reach a second virtual machine, add its `-ports` group to `destinationGroupNames`.

## Step 5: Test

Read the address of the virtual machine on the Mesh:

```bash
kubectl get virtualmachine db -o jsonpath='{.status.vm.internalIP}'
```

From the connected machine, connect to that address on port `50005`:

```bash
nc -vz <internalIP> 50005
```

The connection opens. Other ports on the same virtual machine, such as `22`, time out, because no policy allows them.

To confirm the traffic really goes over the Mesh, stop the client with `netbird down` and repeat the test: it fails. Start the client again with `netbird up` and it works again.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| The connection is refused at once | The network path works and the policy allows it, but nothing listens on the port in the guest. Start the service |
| The connection times out | The policy does not allow the port or the group. Check `sourceGroupNames`, `destinationGroupNames` and `ports` |
| The MeshPolicy cannot find the destination group | The virtual machine is not Ready yet, `meshRoute.enabled` is not `true`, or the port is not listed under `ports.mesh`. The group name must be `<organisation>-<project>-<virtual machine name>-ports` |
| The machine does not appear on the Mesh | The key expired, was revoked, or reached its `usageLimit`. Check the `MachineAccess` claim |

## Cleaning Up

```bash
kubectl delete meshpolicy app-server-to-db
kubectl delete machineaccess app-server
```

Remove the machine from the Mesh dashboard if it stays listed. Remove `ports.mesh` from the virtual machine claim when the port should close.

## Next Steps

- [MachineAccess API reference](../../api-reference/public-apis/machine-access.md) - All fields, key expiry and service access
- [MeshPolicy API reference](../../api-reference/public-apis/mesh-policy.md) - Ports, protocols and one-way rules
- [Virtual Machine API reference](../../api-reference/public-apis/virtual-machine.md) - `meshRoute` and `ports.mesh`
