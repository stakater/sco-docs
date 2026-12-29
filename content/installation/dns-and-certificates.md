# DNS and Certificates

How the platform gets its certificates and its DNS records, which settings of
the `KubeStackConfig` claim decide that, and where each case is described step
by step.

Read this page first if you install on your own domain. It is the map; the
steps are on the [`scobasic` Installation](scobasic.md) and
[Private Certificate Authority](private-ca.md) pages.

## Who creates what

Two settings decide who owns certificates and DNS records:

| Setting | `managed` (the default) | `byo` |
|---|---|---|
| `certificate.type` | The platform issues its certificates itself, through Amazon Route 53 and AWS credentials | You provide a cert-manager `ClusterIssuer`, or the certificate itself |
| `dns.type` | The platform creates the DNS records it needs in Amazon Route 53 | You create the records and keep them up to date |

`managed` works only on a hub that Stakater runs. **On your own domain, set both
to `byo`.** A claim without the two blocks is on `managed`, and the platform
then tries to issue certificates and create records through DNS that is not
yours.

## Choose your case

| Your situation | What you set | Steps |
|---|---|---|
| Your CA is trusted by clients already, and cert-manager can request certificates from it (for example ACME with a DNS-01 solver) | `certificate.type: byo`, `certificate.clusterIssuer`, `dns.type: byo` | [Certificates and DNS](scobasic.md#certificates-and-dns) |
| Your CA is private, and can act as an issuer (ACME, or a sub-CA for your domain) | The same, plus `certificate.privateCA: true` and `ksp up --trusted-ca` | [Option 1: a `ClusterIssuer`](private-ca.md#option-1-a-clusterissuer) |
| Your CA is private, and only hands out certificates | `certificate.type: byo`, `certificate.privateCA: true`, no `clusterIssuer`, and one certificate you install as two Secrets | [Option 2: certificate files](private-ca.md#option-2-certificate-files) |
| The default router and the API server must keep the certificates they serve today | Add `certificate.patchDefaultIngress: false` and `certificate.patchApiServer: false` | [Keeping the default router and API server certificates](scobasic.md#keeping-the-default-router-and-api-server-certificates) |

In every case the claim also needs `openshiftCluster.internal.baseDomain`,
because `dns.type` is `byo`. If you will create hosted OpenShift clusters, they
also need an override, see
[Switch hosted clusters to your DNS](private-ca.md#switch-hosted-clusters-to-your-dns).

!!! warning "Do not install cert-manager yourself"
    The platform installs and manages cert-manager. You create your
    `ClusterIssuer` after `ksp up` has run, not before.

## The settings

All fields are under `spec.parameters` of the `KubeStackConfig` claim.

| Field | Default | What it does |
|---|---|---|
| `certificate.type` | `managed` | Who owns the platform's certificates: `managed` or `byo` |
| `certificate.clusterIssuer` | none | With `byo`: the `ClusterIssuer` the platform requests and renews all its certificates through. Leave it out to install one certificate yourself, see [Option 2: certificate files](private-ca.md#option-2-certificate-files) |
| `certificate.privateCA` | `false` | Run the platform on a CA that clients do not trust by default. Needs `type: byo` and your root CA passed to `ksp up --trusted-ca` |
| `certificate.patchDefaultIngress` | `true` | Whether the platform sets the certificate of the default router. `false` keeps the certificate it serves today. Needs `type: byo` and `ksp-system` 0.0.60 or later |
| `certificate.patchApiServer` | `true` | Whether the platform adds its certificate to the API server for `api.<base>`. `false` keeps the certificates the API server has. Needs `type: byo` and `ksp-system` 0.0.60 or later |
| `dns.type` | `managed` | Who owns the platform's DNS records: `managed` or `byo` |
| `openshiftCluster.internal.baseDomain` | none | The domain that hosted OpenShift clusters get their names under: `api.<cluster>.<domain>` and `*.apps.<cluster>.<domain>`. Required with `dns.type: byo` |
| `openshiftCluster.internal.certificate.clusterIssuer` | The value of `certificate.clusterIssuer` | The issuer for the wildcard certificate of each hosted cluster. Set it when the platform has no issuer of its own, see [Hosted clusters](private-ca.md#hosted-clusters) |
| `openshiftCluster.internal.certificate.duration` | `2160h` | How long a hosted cluster's certificate is valid |
| `openshiftCluster.internal.certificate.renewBefore` | `720h` | How long before it expires a hosted cluster's certificate is renewed |

`<base>` is the cluster domain without its `apps.` prefix: for
`apps.cluster.example.com` it is `cluster.example.com`.

A complete block for a public CA with an issuer:

```yaml
spec:
  parameters:
    certificate:
      type: byo
      clusterIssuer: <cluster-issuer>
    dns:
      type: byo
    openshiftCluster:
      internal:
        baseDomain: <base>
```

## Decide before you install

Some of these settings cannot be changed, or not fully, on a running cluster:

- **`certificate.privateCA`** is set when the cluster is installed. Turning it
  on for a running cluster is not supported.
- **`certificate.patchDefaultIngress` and `certificate.patchApiServer`** are
  set when you first switch to `byo`. Setting one to `false` later does not
  undo what the platform already configured.
- **`openshiftCluster.internal.baseDomain`** is part of the name of every
  hosted cluster. Choose it before the first hosted cluster exists.
- **The override for hosted clusters** must exist before the first hosted
  cluster is created. A hosted cluster created without it takes the default
  path through Amazon Route 53.

## The DNS records you create

With `dns.type: byo` the platform creates no records. You need:

| For | Records | When |
|---|---|---|
| The cluster | `api.<base>` and `*.apps.<base>` | They exist on an installed cluster |
| The platform's second router | `*.public.<base>` | Once `ksp up` has run, and before you create the first organization |
| Each hosted OpenShift cluster | `api.<cluster>.<domain>` and `*.apps.<cluster>.<domain>` | When a user creates the cluster, after you [switch hosted clusters to your DNS](private-ca.md#switch-hosted-clusters-to-your-dns) |
| The platform mesh | Four names under `public.<base>` | Only when `meshPlatform.enabled` is `true` |
| Branded host names | One for each name you choose | Only when you use them, see [Branded URLs](branded-urls.md) |

The addresses and the commands to find them are under
[DNS records](private-ca.md#dns-records). That section applies to every `byo`
installation, with a private CA or without.

## Check the result

1. The claim has the settings you intended:

    ```bash
    oc get kubestackconfig -A -o custom-columns='NAME:.metadata.name,CERTIFICATES:.spec.parameters.certificate.type,ISSUER:.spec.parameters.certificate.clusterIssuer,DNS:.spec.parameters.dns.type,HOSTED-CLUSTER-DOMAIN:.spec.parameters.openshiftCluster.internal.baseDomain'
    ```

1. With an issuer: the issuer is ready, and the certificates are issued.

    ```bash
    oc get clusterissuer
    oc get certificates.cert-manager.io -A
    ```

    Until the issuer is ready the certificates stay pending, and the SCO
    console and the sign-in pages do not load.

1. The names resolve to the addresses you expect, from where your users are:

    ```bash
    dig +short api.<base>
    dig +short test.apps.<base>
    dig +short test.public.<base>
    ```

## What's Next?

- [`scobasic` Installation](scobasic.md) - The installation steps, with the claim files
- [Private Certificate Authority](private-ca.md) - Both private CA options, the names a certificate needs and the DNS records
- [Branded URLs](branded-urls.md) - Your own host names for the console and the sign-in pages
