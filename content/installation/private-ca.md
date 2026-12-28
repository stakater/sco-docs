# Private Certificate Authority

Install SCO on a domain whose certificates come from your own certificate
authority (CA): for example an internal PKI that your users and systems trust,
but the public internet does not.

Decide this **before** installing. Private-CA mode cannot be turned on later.

For an overview of every certificate and DNS setting, with or without a private
CA, see [DNS and Certificates](dns-and-certificates.md).

## Choose how certificates reach the platform

The platform needs certificates for its routers and its API server. With a
private CA they reach it in one of two ways:

| | A `ClusterIssuer` | Certificate files |
|---|---|---|
| How it works | cert-manager requests every certificate from your CA through a `ClusterIssuer` you provide | You install one certificate for the cluster, and the platform serves it |
| Renewal | Automatic | You replace the certificate yourself |
| Hosted OpenShift clusters | Use the same issuer | Need an issuer of their own, see [Hosted clusters](#hosted-clusters) |
| Platform mesh | Available | Stays off |
| Choose it when | Your CA offers ACME, or can give you a sub-CA for your domain | Your CA only hands out certificates |

Both ways need the same three settings:

- `certificate.type: byo` and `certificate.privateCA: true` in the `KubeStackConfig` claim
- your root CA certificate, passed to `ksp up` with `--trusted-ca`

## Trust your CA

Pass the root certificate of your CA to `ksp up`:

```bash
ksp up ... --trusted-ca root-ca.pem
```

- The file holds one or more root certificates in PEM format. It must not hold a private key.
- `ksp up` adds them to the cluster's trusted CA bundle. The nodes pick up the bundle without rebooting.

### On a cluster with a hosted control plane

If the cluster you install on is itself a hosted cluster, its control plane runs
on another cluster, the hosting cluster. Check with:

```bash
oc get infrastructure cluster -o custom-columns=CONTROL-PLANE:.status.controlPlaneTopology
```

`External` means a hosted control plane. The trust of such a cluster cannot be
changed from inside it: its proxy configuration is read-only, and its trusted CA
bundle is copied from the `HostedCluster` on the hosting cluster. From `ksp`
v2.11.1 on, `ksp up` detects this before it installs anything. It writes
nothing, and stops with a message that names the steps below.

Set the trust on the hosting cluster **before** you run `ksp up`. If you do not
administer the hosting cluster, ask whoever does.

1. In the namespace of the `HostedCluster`, create a ConfigMap whose key
   `ca-bundle.crt` holds your root CA:

    ```bash
    oc create configmap <trust-bundle> -n <hostedcluster-namespace> \
      --from-file=ca-bundle.crt=root-ca.pem
    ```

    If the `HostedCluster` already names a ConfigMap in
    `.spec.additionalTrustBundle`, add your root CA to that ConfigMap instead,
    under the same key.

1. Set `.spec.additionalTrustBundle.name` of the `HostedCluster` to the
   ConfigMap. The nodes then trust your CA. This replaces the worker nodes.
1. Set `.spec.configuration.proxy.trustedCA.name` of the `HostedCluster` to the
   same ConfigMap. The hosted cluster's proxy configuration then points at it,
   and the ConfigMap is copied into `openshift-config` of the hosted cluster.
1. When the worker nodes are back, run `ksp up` with the same `--trusted-ca`.
   It finds your CA in the bundle and goes on.

The API server certificate of such a cluster is also set on the
`HostedCluster`, and the cluster rejects a change from inside. Add
`patchApiServer: false` to the `certificate` block of the claim, see
[Keeping the default router and API server certificates](scobasic.md#keeping-the-default-router-and-api-server-certificates).

## Option 1: a `ClusterIssuer`

1. Choose a cert-manager `ClusterIssuer` backed by your CA. Either:
    - a CA issuer that signs with a **sub-CA** your CA issued for your domain. Ask for one limited to your domain (name constraints), so it cannot sign anything else.
    - an ACME issuer, if your CA offers ACME. The platform's certificates are wildcards, so the issuer must use a **DNS-01** solver. HTTP-01 does not work.
1. Name it in the claim:

    ```yaml
    certificate:
      type: byo
      privateCA: true
      clusterIssuer: <cluster-issuer>
    dns:
      type: byo
    openshiftCluster:
      internal:
        baseDomain: <base>   # required with dns.type: byo, see DNS records
    ```

1. Create the `ClusterIssuer` once `ksp up` has run. The platform installs cert-manager itself, so on a new cluster you cannot create the issuer earlier, and you must not install cert-manager yourself. `ksp up` warns that the issuer was not found; on a new cluster that is expected. See [Certificates and DNS](scobasic.md#certificates-and-dns) for the commands.

The platform then requests and renews all of its certificates through that issuer.

## Option 2: certificate files

!!! note "Needs `ksp` v2.9.0 or later"
    Earlier `ksp` releases require a ClusterIssuer when `privateCA` is set. See the
    [KubeStack+ CLI](prerequisites.md#kubestack-cli-ksp) table.

### The certificate

Ask your CA for **one** certificate with these names. `<base>` is the cluster
domain without its `apps.` prefix: for `apps.cluster.example.com` it is
`cluster.example.com`.

| Name | Served by |
|---|---|
| `api.<base>` | the API server |
| `*.apps.<base>` | the default router: the OpenShift console and platform routes |
| `*.public.<base>` | the platform's second router: the sign-in pages and the SCO console |

Add any branded host names you use.

!!! warning "A wildcard covers one level only"
    `*.cluster.example.com` covers `console.cluster.example.com`, but **not**
    `console.apps.cluster.example.com`. A single wildcard on `<base>` is not
    enough: the certificate needs `*.apps.<base>` and `*.public.<base>` by name.

`*.public` does not mean the router faces the internet. It is the platform's
second router, and it needs its own `LoadBalancer` address. On `scobasic`, that
address comes from your load balancer.

You need the certificate **with its full chain** (the certificate, then any
intermediate CA certificates, without the root) and its private key.

### Install it before `ksp up`

Create the Secret `cluster-certificate` in **both** namespaces:

```bash
for ns in openshift-ingress openshift-config; do
  oc create secret tls cluster-certificate \
    --cert=full-chain.pem --key=key.pem -n "$ns" \
    --dry-run=client -o yaml | oc apply -f -
done
```

### The claim

Leave out `clusterIssuer`:

```yaml
certificate:
  type: byo
  privateCA: true      # no clusterIssuer: the certificate comes from the Secrets
dns:
  type: byo
openshiftCluster:
  internal:
    baseDomain: <base>   # required with dns.type: byo, see DNS records
```

### What `ksp up` checks

Before it applies the claims, `ksp up` checks both Secrets:

- they exist, are TLS Secrets and hold a key
- the certificate covers the names above: `*.apps` and `*.public` in `openshift-ingress`, `api` in `openshift-config`
- it chains to a root you passed with `--trusted-ca`
- it has not expired. It warns when it expires within 30 days.

If a check fails, `ksp up` stops and prints the command to create the Secrets.

### Renew the certificate

Before the certificate expires, get a new one from your CA and run the same
command again for both namespaces. The routers and the API server load it within
a minute, without restarting.

The platform does not remind you. Track the expiry date yourself.

### Limits

- You renew the certificate by hand.
- The platform mesh stays off. It needs an issuer.
- Hosted OpenShift clusters need an issuer, see [Hosted clusters](#hosted-clusters).

## Hosted clusters

Every hosted OpenShift cluster gets its own wildcard certificate,
`*.apps.<cluster>.<base>`, when a user creates it. That needs an issuer.

- With **Option 1**, hosted clusters use your `ClusterIssuer`.
- With **Option 2**, name an issuer for hosted clusters in the `KubeStackConfig` claim. It can be an ACME issuer (DNS-01) or a CA issuer with a sub-CA limited to your domain:

    ```yaml
    openshiftCluster:
      internal:
        baseDomain: <base>
        certificate:
          clusterIssuer: <hosted-cluster-issuer>
    ```

Without it, hosted-cluster certificates are never issued.

## DNS records

With `dns.type: byo` you create the records yourself:

| Record | Points to |
|---|---|
| `api.<base>` | the API address of the cluster |
| `*.apps.<base>` | the ingress address of the cluster |
| `*.public.<base>` | the `LoadBalancer` address of the second router |

Create the `*.public.<base>` record before you create the first organization, see
[A new organization stays not ready because of its Vault](scobasic.md#a-new-organization-stays-not-ready-because-of-its-vault).

Find the second router's address with:

```bash
oc get svc -n openshift-ingress | grep LoadBalancer
```

!!! tip "Put records where the name is served"
    - If `<base>` is a delegated zone, create the records **in that zone**. Records in its parent zone are ignored.
    - Many DNS consoles add the zone name for you. There, enter only the prefix, such as `api.mycluster`, not the full name.

### Records for hosted clusters

With `dns.type: byo` the claim must name the domain for hosted OpenShift
clusters, in `openshiftCluster.internal.baseDomain`. It is a domain whose
records you can create; `<base>` works. The platform does not accept the claim
without it, see
[`scobasic` Installation](scobasic.md#the-claim-reports-dnstype-is-byo).

Each hosted cluster needs two more records under that domain. With
`baseDomain: <base>` they are `api.<cluster>.<base>` and
`*.apps.<cluster>.<base>`. The platform lists them, with their addresses, in
`status.dns` of the cluster's infrastructure resource on the management cluster.
A platform administrator reads them there; the project user's view of the cluster
does not show them:

```bash
oc get openshiftclusters.infrastructure.stakater.com -A \
  -o custom-columns=CLUSTER:.metadata.name,RECORDS:.status.dns.records
```

#### Switch hosted clusters to your DNS

`dns.type` and `aws.enabled` of the claim apply to the platform itself. They do
not reach the settings for hosted OpenShift clusters, which create their DNS
records in Amazon Route 53 and back up their control plane to Amazon S3 by
default. On a cluster with `dns.type: byo`, switch both off with an override
before the first hosted cluster is created:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: <cluster-name>-crossplane-package-openshift-cluster-public-addon-env-override
  labels:
    kubestack.stakater.com/config-scope: addon
    kubestack.stakater.com/addon-name: crossplane-package-openshift-cluster-public
data:
  SCOBASIC-OCP-VALUES: |
    openshiftPublicClusterConfig:
      dns:
        type: byo
      etcdBackup:
        enabled: false
```

- `<cluster-name>` is `spec.parameters.name` of the `KubeStackConfig` claim.
- `dns.type: byo` makes each hosted cluster list its records in `status.dns`
  instead of creating them in Route 53.
- `etcdBackup.enabled: false` turns off the backup of each hosted cluster's
  control plane to S3. Hosted clusters then have no such backup. Leave this
  line out only if the cluster has `aws.enabled: true` and AWS credentials.
- Do not add a version key to this override. It would hold the package back.

Apply it, then check that the setting arrived:

```bash
oc apply -f hosted-cluster-dns-override.yaml
oc get environmentconfig openshift-public-cluster-config -o jsonpath='{.data.dns}{"\n"}'
```

The output must show `"type":"byo"`.

### Records for the platform mesh

The platform mesh is off by default on `scobasic`. If you turn it on with
`meshPlatform.enabled: true`, four of its names need a record of their own.
Each points to the `LoadBalancer` address of its own Service, not to the second
router:

| Record | Points to the `LoadBalancer` address of |
|---|---|
| `mesh-signal-grpc-platform.public.<base>` | Service `mesh-platform-signal-lb` in `stakater-mesh-platform` |
| `mesh-relay.public.<base>` | Service `mesh-platform-relay-lb` in `stakater-mesh-platform` |
| `mesh-mgmt-grpc-platform.public.<base>` | Service `mesh-platform-lb` in `stakater-mesh-platform` |
| `stunner.public.<base>` | Service `stunner` in `stakater-stunner` |

Find the addresses with:

```bash
oc get svc -n stakater-mesh-platform mesh-platform-signal-lb mesh-platform-relay-lb mesh-platform-lb
oc get svc -n stakater-stunner stunner
```

These names are more specific than `*.public.<base>`, so they take precedence
over the wildcard. Without them the wildcard sends mesh traffic to the second
router, which cannot serve it: machines cannot join a private network, although
the mesh components on the cluster look healthy. If a Service is created again
and gets a different address, change its record.

## Clients

Clients that talk to the cluster must trust your root CA:

- **`oc`**: `oc login https://api.<base>:6443 --certificate-authority=root-ca.pem`, or add the root to your operating system's trust store.
- **Browsers**: import the root as a trusted certificate authority.

## What's Next?

- [`scobasic` Installation](scobasic.md)
- [OpenShift Installation](openshift.md)
