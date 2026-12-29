# How to Connect to an OpenShift Cluster

Learn how to reach a provisioned OpenShift cluster: join your organisation's mesh, open the cluster console, and sign in with your organisation identity.

Sam, a senior platform engineer at ACME Corp, has just provisioned a private cluster for a product team with [an OpenShiftCluster claim](provision-openshift-cluster.md). Before handing it over, Sam needs to confirm the team can reach the console and the API from their laptops.

## Prerequisites

- An [OpenShift cluster](provision-openshift-cluster.md) whose claim reports `READY=True`
- The [NetBird client](https://docs.netbird.io/how-to/installation) installed on your device. The CLI alone is enough; the GUI is optional
- Membership of a group listed under the cluster's `access.groups`. For a **private** cluster, that one membership gives you both the network path over the mesh and a role once you are signed in
- For a **private** cluster, a Mesh enabled for your organisation

## What Private Means

A cluster created with the networking mode **Private** has no public address at all. Its API, console, sign-in endpoint and every application route are reachable only from devices enrolled in your organisation's mesh. Traffic from inside the cluster to the internet still works, so package installs and image pulls are unaffected.

A **Public** cluster is reachable from anywhere and needs none of the mesh steps below. Choose the mode when you create the cluster: it is the **Mode** field under **Advanced** in the create form.

Converting an existing public cluster to private is an administrator-assisted change that needs a maintenance window, not a field to flip yourself. The cluster keeps its workloads and configuration, but every node is replaced, so all workloads restart, and load balancers created on the cluster can lose their public address. Ask your platform administrator to plan it with you.

You can publish individual HTTP/HTTPS (80/443) applications from a private cluster to the internet yourself, with `networking.publicIngresses` on the claim: see [Publish an Application from a Private Cluster](provision-openshift-cluster.md#publish-an-application-from-a-private-cluster). Other ports cannot be published this way.

## How Access Works

Being in a group listed under `access.groups` gives you both the network path and a role. `<cluster>-mesh-access` is only for people who need network access without a role on the cluster. The two failure modes look nothing alike:

| What is missing | Symptom | Who is affected |
|-----------------|---------|-----------------|
| A network path to the cluster's console, API and sign-in endpoints | Pages time out and nothing ever loads | Anyone not in a group under `access.groups` and not in `<cluster>-mesh-access`, or whose device is not enrolled in the mesh |
| A role on the cluster | You sign in successfully and land on an empty console that invites you to create a project | Members of `<cluster>-mesh-access` only |

The highest role `access.groups` can grant is `customer-admin`. `cluster-admin` cannot be granted through the claim.

!!! note
    There is no local `kubeadmin` login on a cluster provisioned by the platform. The console sends you straight to your organisation's sign-in page, so an identity in your organisation is the only way in.

## Step 1: Read the Cluster's Addresses

Open the cluster in the console. Clusters are under **Containers** in the sidebar. A cluster that is still provisioning shows **Unknown** in the list until its control plane reports in:

![The OpenShift cluster list in the console]({{ screenshot: cluster-list }})

The detail page shows the phase and the access grants. The addresses are further down, in the **Status** block, which only renders in **Advanced** mode. Switch the toggle at the top right and scroll to it:

![A cluster detail page in Advanced mode, with the Status block showing the API endpoint and console URL]({{ screenshot: cluster-detail-advanced }})

The same values are on the claim status:

```bash
kubectl get openshiftcluster my-cluster -o jsonpath="{.status.consoleUrl}"
kubectl get openshiftcluster my-cluster -o jsonpath="{.status.apiEndpoint}"
```

## Step 2: Join Your Organisation's Mesh

If your organisation has the mesh enabled, its default Mesh is under **Networking** in the sidebar; otherwise ask your platform administrator to enable it. The Mesh detail page shows the **Management URL** you enrol against:

![The organisation's default Mesh detail page, showing the management URL]({{ screenshot: mesh-detail }})

The management URL is not a web page. Opening it in a browser shows "page not found"; it is only ever passed to the NetBird client. Enrol your device:

```bash
netbird up --management-url=<management URL from the Mesh detail page>
```

A browser window opens for single sign-on. Leave the command running until the browser flow completes: the client owns the sign-in callback, and interrupting it makes a successful login look like a failure.

Confirm the client is connected:

```bash
netbird status
```

`Management` and `Signal` should both read `Connected`. `Networks: -` in that output is cosmetic and does not mean routes are missing. Allow a minute or two after enrolling before the cluster's addresses respond.

Check that you are connected to the right mesh. `netbird status -d` prints `Management: Connected to <URL>`, and that URL must match the Management URL on the Mesh detail page. A device that has enrolled before keeps its saved management URL, and `netbird up --management-url=<URL>` does not replace it. To use another mesh, see [Clusters in More Than One Region or Organisation](#clusters-in-more-than-one-region-or-organisation).

!!! tip
    Group membership takes effect at sign-in. If you were added to a group under `access.groups`, or to `<cluster>-mesh-access`, after you enrolled, run `netbird down` and then `netbird up` again so your new membership is picked up.

See [Create a Mesh](create-mesh.md) for the full enrolment walkthrough and [One Identity Across Your Organisation](../../cloud-user-guide/authentication/organisation-identity.md) for multi-account caveats.

### Clusters in More Than One Region or Organisation

Use one NetBird profile for each mesh, so each keeps its own enrolment:

```bash
netbird down
netbird profile add <name>
netbird profile select <name>
netbird up --management-url=<management URL from the Mesh detail page>
```

Switch with `netbird down`, `netbird profile select <name>` and `netbird up`. Connect to one mesh at a time: meshes in different regions route the same `172.30.0.0/16` addresses, so a second connection cannot reach its cluster.

## Step 3: Open the Cluster Console

Open the **Console URL** from Step 1 in your browser. The cluster console uses your organisation's single sign-on. If you are already signed in to the Stakater Cloud Orchestrator console in the same browser, it signs you in without a prompt; otherwise you are redirected to your organisation's sign-in page. Either way you land on the cluster's **Projects** page:

![The hosted cluster console after sign-in, showing the Projects page](images/hosted-cluster-console.png)

!!! note
    A fresh cluster shows no projects and offers to create one. That is normal when you have a role but nothing has been deployed yet. If you expected to see existing projects and do not, your network path works but your group has no role that covers them: ask whoever owns the claim to check your group and its role under `access.groups`.

!!! note
    The first sign-in can show `Invalid parameter` or "state did not contain a valid CSRF token". It is harmless. Open the console URL again rather than refreshing the page, because a refresh replays the expired sign-in.

### If the Console Does Not Resolve

A private cluster's hostnames deliberately resolve to internal addresses. Many corporate and ISP resolvers refuse internal addresses for public hostnames as a security measure, so the page fails with a DNS error even though the mesh is connected. Check whether a public resolver answers where yours does not:

```bash
nslookup console-openshift-console.apps.<cluster>.<base-domain>
nslookup console-openshift-console.apps.<cluster>.<base-domain> 8.8.8.8
```

If only the second one answers, route those domains to a public resolver. Two domains are involved: the cluster's own domain, and the sign-in endpoint, which lives on the platform's domain. On macOS:

```bash
sudo mkdir -p /etc/resolver
printf 'nameserver 8.8.8.8\n' | sudo tee /etc/resolver/<cluster>.<base-domain>
printf 'nameserver 8.8.8.8\n' | sudo tee /etc/resolver/<platform sign-in domain>
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

The sign-in domain is the host part of the address your browser reports as unreachable after the redirect, for example `oauth-hypershift-<cluster>.<platform-domain>`. Remove the files to undo.

On Linux with `systemd-resolved`, set the same per-domain forwarding on your network interface. `ip route show default` names it:

```bash
sudo resolvectl dns <interface> 8.8.8.8
sudo resolvectl domain <interface> '~<cluster>.<base-domain>' '~<platform sign-in domain>'
```

`sudo resolvectl revert <interface>` undoes it, and the setting is also lost when the interface reconnects.

Windows has no per-domain resolver files. Set a public resolver as the DNS server of your network adapter instead.

### If the Connection Fails Straight Away

A cluster's addresses are in `172.30.0.0/16`. If a network on your own machine uses that range, your operating system sends the traffic there instead of into the mesh. Docker networks and some VPNs commonly do. `netbird status` still reads `Connected`, but the connection fails within a few seconds, often with `No route to host`. In `curl -v` output the failed connection comes from a local `172.30.x.x` address.

Look up the cluster's address, then check which interface your machine uses to reach it:

```bash
nslookup console-openshift-console.apps.<cluster>.<base-domain>
ip route get <address>          # Linux
route -n get <address>          # macOS
```

The interface must be NetBird's: `wt0` on Linux, a `utun` interface on macOS. On Windows, `Find-NetRoute -RemoteIPAddress <address>` in PowerShell must name the NetBird adapter.

If it names another interface, find what owns the range, for example with `ip -br addr | grep 172.30` and `docker network ls`. Remove that network or recreate it on another subnet. To stop Docker from assigning this range again, set a different default address pool in `/etc/docker/daemon.json` and restart Docker:

```json
{"default-address-pools": [{"base": "10.200.0.0/16", "size": 24}]}
```

### If Pages Hang or Load Only Partly

The mesh tunnel has a default MTU of 1280. A relayed connection, or a VPN between you and the cluster, can carry less than that. The platform adjusts the packet size of connections to your clusters so they fit, and you can keep the default.

On an older platform version, or on a path narrower than the platform allows for, larger packets are dropped without an error. Small requests still get through, so the symptoms are misleading:

- `netbird status` reads `Connected`, and `nslookup` and `curl` against the console succeed
- the browser stays on a blank page, hangs on the redirect to the sign-in page, or loads the console frame without its content
- `oc` commands that return a lot of output stall

Check the tunnel MTU on Linux. A value saved on an earlier connection stays in effect:

```bash
ip link show wt0 | grep -o "mtu [0-9]*"
```

If the symptoms match, tell your platform administrator, and reconnect with a smaller MTU until it is fixed:

```bash
netbird down
netbird up --mtu 1200 --management-url=<management URL>
```

You are usually not asked to sign in again. The setting is kept for later connections on that device. To go back to the default later, run `netbird up --mtu 1280`.

## Step 4: Connect with the CLI

In the cluster console, open your user menu and choose **Copy login command** to get a token:

![The user menu in the cluster console, with Copy login command at the top](images/hosted-cluster-console-user-menu.png)

Log in with the **hostname** from the API endpoint. The raw IP address times out, because TLS and routing are set up for the name:

```bash
oc login --token=<token> --server=https://api.<cluster>.<base-domain>:6443
```

Verify:

```bash
oc whoami
oc get projects
```

## Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Console or API times out | Not enrolled in the mesh, or not in a group under `access.groups` or in `<cluster>-mesh-access` | Check `netbird status`; ask whoever owns the claim to add your group under `access.groups`; run `netbird down` and `netbird up` again |
| `Invalid parameter` or a CSRF token error on first sign-in | The sign-in expired before it completed | Open the console URL again; do not refresh |
| `DNS address could not be found` for the console or the sign-in page | Your local resolver drops private-address answers | Per-domain public resolver entries, see [If the Console Does Not Resolve](#if-the-console-does-not-resolve) |
| `No route to host` or an immediate connection failure while `netbird status` reads `Connected` | A local network (often Docker or a VPN) uses `172.30.0.0/16` and takes the traffic | Check `ip route get <address>`; remove or re-address the local network, see [If the Connection Fails Straight Away](#if-the-connection-fails-straight-away) |
| Blank page, a hang on the sign-in redirect, or a console frame with no content, while `curl` to the same address works | MTU too large for the path to the cluster, on an older platform version or a narrow path | Tell your platform administrator; until then reconnect with `netbird up --mtu 1200`, see [If Pages Hang or Load Only Partly](#if-pages-hang-or-load-only-partly) |
| Console or API times out, and `netbird status -d` shows a different management URL from the Mesh detail page | The device is still enrolled in another mesh (another region or organisation); a saved profile keeps its management URL | Create and select a profile for this mesh, see [Clusters in more than one region or organisation](#clusters-in-more-than-one-region-or-organisation) |
| `oc login` times out against an IP | Connecting by address instead of name | Use `https://api.<cluster>.<base-domain>:6443` |
| Signed in, console is empty | Network access only, through `<cluster>-mesh-access`, with no role | Add your group under `access.groups` on the claim |

## What's Next?

- [Provision an OpenShift Cluster](provision-openshift-cluster.md) - Create another cluster or change its access groups
- [Create a Mesh](create-mesh.md) - Enrol more devices and manage mesh groups
- [Expose an Internal Service via the Mesh](expose-service-via-mesh.md) - Publish services running on the cluster to mesh peers
