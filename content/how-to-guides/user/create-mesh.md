# How to Create a Mesh

Learn how to provision a private mesh network for your organisation and enrol your first device.

Emma, a developer at ACME Corp, wants her team's laptops to reach internal services — a Vault, staging APIs, databases — without VPN appliances or public endpoints. A Mesh gives every enrolled device an encrypted, peer-to-peer network governed by her organisation's single sign-on.

## Prerequisites

- A [Project](create-project.md) already created
- The `mesh.network.cloud.stakater.com` API available
- `kubectl` configured with your project kubeconfig
- The [NetBird client](https://docs.netbird.io/how-to/installation) on any device you want to enrol

> Your organisation may already include a Mesh by default — check with your organisation administrator before creating one.

## What Gets Created

When you create a Mesh claim, the platform provisions:

- A private **mesh network** for your organisation — management, signalling, and relay infrastructure
- A **web dashboard** for managing peers, groups, and access policies, behind your organisation's single sign-on
- Automatic publishing of platform services (such as your organisation's [Vault](access-vault.md)) to Mesh peers, with publicly-trusted TLS

## In the Console

Meshes are under **Networking** in the sidebar. Check the list before you create anything — your organisation may already have one:

![The Mesh list in the console]({{ screenshot: mesh-list }})

The create form is as short as the claim, because a Mesh has no user-tunable fields. A name is all it asks for:

![The Create Mesh form]({{ screenshot: mesh-create }})

## Step 1: Define a Mesh Claim

Create a file named `mesh.yaml`:

```yaml
apiVersion: network.cloud.stakater.com/v1
kind: Mesh
metadata:
  name: my-mesh
spec:
  parameters: {}
```

That's the entire claim — the Mesh takes no user-tunable fields.

## Step 2: Apply the Claim

```bash
kubectl apply -f mesh.yaml
```

## Step 3: Verify the Mesh

```bash
kubectl get mesh my-mesh
```

Wait for `READY: True`.

## Step 4: Open the Dashboard

Open the Mesh in the console. Its detail page shows the **Dashboard URL**, and next to it the management URL you will need in [Step 5](#step-5-enrol-a-device):

![A Mesh detail page, showing the dashboard and management URLs]({{ screenshot: mesh-detail }})

Follow the Dashboard URL and sign in with your organisation account. From here you manage peers, define groups, and write access policies — or manage groups and policies declaratively with `MeshGroup` / `MeshPolicy` claims.

## Step 5: Enrol a Device

Install the NetBird client on a laptop, then point it at your organisation's management URL from [Step 4](#step-4-open-the-dashboard). On macOS you can do this in the desktop app; on Linux and headless machines, use the CLI.

### macOS (desktop app)

1. Open the NetBird app, go to **Settings** > **General**, and scroll down to **Connection**. Under **Management Server** it offers two options, **Cloud** and **Self-hosted**:

    ![The Connection section of the NetBird settings, with the Cloud and Self-hosted options](../../images/netbird-macos-connection.png)

1. Select **Self-hosted**, paste the management URL from Step 4, and click **Save**:

    ![Self-hosted selected, with the management URL filled in](../../images/netbird-macos-self-hosted.png)

1. Click **Connect**. NetBird opens a browser for single sign-on — sign in with your organisation account. When the browser flow completes, the app shows **Connected**:

    ![The NetBird app in the connected state](../../images/netbird-macos-connected.png)

!!! tip
    On its first launch, the app opens a **Set up NetBird** window with the same choice. Pick **Self-hosted** there, enter the management URL, and go on to the **Connect** step.

### CLI (Linux and headless machines)

In the dashboard, open **Add Peer** and copy the enrolment command it shows — it already includes your organisation's management URL:

```bash
netbird up --management-url=<your organisation's management URL>
```

This opens a browser for single sign-on — leave the command running until the browser flow completes.

Either way, use a private window if you need to enrol as a different user than your current browser session. See [One Identity Across Your Organisation](../../cloud-user-guide/authentication/organisation-identity.md) for enrolment caveats and multi-account profiles. After registration the device appears in the dashboard and can be assigned to groups.

!!! note "Try a lower MTU"
    If the device is enrolled but traffic over the mesh does not get through, one possible cause is a network that drops packets at NetBird's default MTU. To check for it, set the MTU to `1200`, then disconnect and connect again. In the macOS app, go to **Settings** > **Advanced**, set **MTU** under **Interface**, and click **Save Changes**. With the CLI, run `netbird down`, then run `netbird up` again with `--mtu 1200` added.

## Step 6: Reach Services over the Mesh

- **Platform services** are published automatically. An enrolled laptop reaches your organisation's [Vault](access-vault.md) at `https://bao.<organisation>.mesh.<cluster-domain>` with a publicly-trusted certificate.
- **Your own services** can be advertised to Mesh peers with a [MeshRouter](expose-service-via-mesh.md).

## Related

- [Mesh API reference](../../api-reference/public-apis/mesh.md)
- [Expose an internal service via the Mesh](expose-service-via-mesh.md)
- [Access Your Organisation's Vault](access-vault.md)
