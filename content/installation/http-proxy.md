# Installing Behind an HTTP Proxy

Install SCO on an OpenShift cluster that can reach the internet only through an HTTP or HTTPS proxy.

You configure the proxy once, in OpenShift. `ksp up` reads it from the cluster and passes it to every platform component that downloads something. There is no extra flag.

## Prerequisites

- OpenShift's cluster-wide proxy is configured: `proxy/cluster` shows your proxy in its **status**. See [Configuring the cluster-wide proxy](https://docs.redhat.com/en/documentation/openshift_container_platform/latest/html/networking/enable-cluster-wide-proxy) in the OpenShift documentation.
- `ksp` with cluster proxy support (2.13.0 or later). It installs a platform release that keeps the proxy after the platform takes over its own components.
- Your proxy allows the destinations in [Destinations the proxy must allow](#destinations-the-proxy-must-allow).

Check the proxy that OpenShift applies:

```bash
oc get proxy cluster -o jsonpath='{.status}{"\n"}'
```

The output must show `httpProxy` or `httpsProxy`. If it is empty, `ksp up` installs without a proxy.

!!! note "Hosted OpenShift clusters"
    On a hosted control plane, the proxy is set on the `HostedCluster` on the hosting cluster (`.spec.configuration.proxy`), not inside the cluster. Once it is set there, the hosted cluster's `proxy/cluster` status shows it.

!!! warning "Set the proxy before the first install"
    `ksp up` passes the proxy on when it installs the platform. Running it again on a cluster where the platform is already installed does not change the proxy settings of the installed components.

## What `ksp up` does with the proxy

`ksp up` reads `httpProxy`, `httpsProxy` and `noProxy` from the status of `proxy/cluster`, adds two entries to `noProxy`, and sets the result on:

- the platform's package manager, so it can download the platform packages;
- the platform's providers and functions, which download charts and configuration modules while they work;
- the cluster defaults, so the platform keeps the same proxy on everything it manages after the installation.

The two entries it adds to `noProxy`:

| Entry | Why |
|-------|-----|
| `.<your platform domain>` | Platform components call each other through their routes (sign-in, secret store, GitOps). These calls stay in the cluster. |
| `.crossplane-system` | The platform's package manager calls its functions by a short in-cluster name, which the `.svc` entry from OpenShift does not cover. |

## Destinations the proxy must allow

Allow HTTPS (`CONNECT` on port 443) to these hosts. They were taken from a test installation (SCO-Basic) behind a proxy with all other egress blocked.

| Host | Used for |
|------|----------|
| `ghcr.io` | Platform charts, packages and images |
| `pkg-containers.githubusercontent.com` | Downloads behind `ghcr.io` |
| `xpkg.upbound.io`, `xpkg.crossplane.io` | Upstream function packages |
| `*.cloudfront.net` | Downloads behind `xpkg.upbound.io` |
| `quay.io`, `cdn01.quay.io` | OpenShift and upstream images |
| `registry.redhat.io`, `registry.connect.redhat.com`, `access.redhat.com` | Red Hat operator images |
| `registry-1.docker.io`, `auth.docker.io`, `production.cloudfront.docker.com` | Upstream images (Docker Hub) |
| `europe-docker.pkg.dev` | Upstream images |
| `api.openshift.com`, `infogw.api.openshift.com`, `console.redhat.com` | OpenShift update service and telemetry |
| `github.com` | Upstream release downloads |

Your own installation can need more, for example the endpoints of the observability or alerting service you connect. If a component cannot download something, the proxy's access log shows the host it tried.

## Setting the proxy yourself

To use a proxy that differs from the cluster's, set `clusterDefaults.proxy` in the file you pass with `--environment-config`. `ksp up` then keeps your value as it is and does not add entries to it.

```yaml
clusterDefaults:
  proxy:
    httpProxy: http://proxy.example.com:3128
    httpsProxy: http://proxy.example.com:3128
    noProxy: .cluster.local,.svc,.crossplane-system,.apps.example.com,10.128.0.0/14,172.30.0.0/16
```

!!! warning "Include `.crossplane-system`"
    Add `.crossplane-system` and your platform domain to `noProxy` yourself. The same applies if you set proxy variables on platform deployments by hand, for example with `oc set env`. Without `.crossplane-system` the platform cannot reach its own functions, and every claim stops at its first step (see [Troubleshooting](#troubleshooting)).

## Verify

```bash
# The proxy reached the platform's package manager
oc get deploy crossplane -n crossplane-system \
  -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}' | grep -i proxy

# The cluster defaults carry it
oc get environmentconfig cluster-defaults -o jsonpath='{.data.clusterDefaults.proxy}{"\n"}'

# The platform renders
oc get kubestackconfig -A
```

## Troubleshooting

### Claims stop with `503 Service Unavailable`

The claim's status shows an error like this:

```text
cannot run Function "function-environment-configs": ... failed to do connect handshake,
response: "HTTP/1.1 503 Service Unavailable ... X-Squid-Error: ERR_DNS_FAIL"
```

The platform sent a call to one of its own functions through the proxy. `noProxy` is missing `.crossplane-system`. If you set the proxy yourself, add the entry (see [Setting the proxy yourself](#setting-the-proxy-yourself)).

### Downloads time out or return `403`

The proxy refused or never answered a destination. Check the proxy's access log for the host, and allow it.

## What's Next?

- [OpenShift Installation](openshift.md) - Install SCO on OpenShift
- [Private Certificate Authority](private-ca.md) - Install with certificates from your own CA
- [Platform Configuration](configuration.md) - How platform settings are managed
