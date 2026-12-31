# Build a Mirror Registry Host

Build the host that serves container images, charts and packages to a cluster that has no internet access.

In an air-gapped installation the cluster pulls everything from one registry that you run. This page builds that registry on a single Linux virtual machine. It does not fill the registry; see [What's next](#whats-next).

## How the pieces fit

| Piece | Internet access | Role |
|---|---|---|
| Mirror host | Yes, outbound | Downloads content and serves it on port 443 |
| Cluster nodes | Only to the mirror host | Pull every image from the mirror |
| Your workstation | Yes | Reaches the mirror host over SSH |

The mirror host must exist before the cluster is installed, so it cannot run on the cluster it serves.

## Prerequisites

- A virtual machine with a public or routed address that the cluster nodes can reach on TCP 443.
- The address your cluster nodes leave their network with (their egress address). The registry accepts only this address.
- SSH access to the virtual machine with `sudo`.

### Size

| Resource | Value | Why |
|---|---|---|
| CPU | 4 | Enough for the registry and the mirroring tools |
| Memory | 16 GiB | The mirroring tools hold image indexes in memory |
| System disk | 50 GiB | Operating system and tools |
| Data disk | 200 GiB, separate volume | Registry content. Put it under LVM so you can add a volume later |
| Operating system | CentOS Stream 9 or RHEL 9 | The commands on this page are written for it |

The examples use these invented values. Replace them with yours.

| Value | Example |
|---|---|
| Mirror host address | `192.0.2.10` |
| Mirror host name | `mirror.example.com` |
| Cluster egress address | `198.51.100.20` |
| Data disk | `/dev/vdb` |

## Step 1: Prepare the data disk

Run every command on this page on the mirror host, as `root`.

```bash
dnf -y install lvm2 podman httpd-tools openssl firewalld

pvcreate /dev/vdb
vgcreate data /dev/vdb
lvcreate -l 100%FREE -n data data
mkfs.xfs /dev/data/data
mkdir -p /data
echo '/dev/data/data /data xfs defaults 0 0' >> /etc/fstab
mount /data

mkdir -p /data/registry/{certs,auth,data} /data/mirror
chmod 700 /data/registry/auth /data/mirror
```

`/data/mirror` is for the pull secrets and the mirroring workspace. Keep it readable by `root` only.

## Step 2: Create a certificate authority and a server certificate

The cluster must trust the registry's certificate. If your organisation has a CA, request a certificate for the mirror host from it and skip to Step 3. Otherwise create a CA for the mirror:

```bash
cd /data/registry/certs

openssl req -x509 -newkey rsa:4096 -nodes -days 3650 \
  -keyout ca.key -out ca.crt -subj "/CN=mirror-ca"

openssl req -newkey rsa:4096 -nodes \
  -keyout tls.key -out tls.csr -subj "/CN=mirror.example.com"

printf 'subjectAltName=DNS:mirror.example.com,IP:192.0.2.10\n' > san.ext

openssl x509 -req -in tls.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 825 -extfile san.ext -out tls.crt

chmod 600 ca.key tls.key
```

- List every name and address that clients use in `subjectAltName`. A client that connects by IP address needs the `IP:` entry.
- `ca.crt` is the file you give to the cluster as a trusted CA. `ca.key` never leaves the host.

## Step 3: Create the registry login

```bash
(umask 077; openssl rand -hex 20 > /data/registry/auth/password)
htpasswd -Bbn mirror "$(cat /data/registry/auth/password)" > /data/registry/auth/htpasswd
```

The user is `mirror`. The password stays in `/data/registry/auth/password`.

## Step 4: Run the registry

Create `/etc/systemd/system/mirror-registry.service`:

```ini
[Unit]
Description=Mirror registry
After=network-online.target
Wants=network-online.target

[Service]
Restart=always
ExecStartPre=-/usr/bin/podman rm -f mirror-registry
ExecStart=/usr/bin/podman run --name mirror-registry --rm --network host \
  -v /data/registry/data:/var/lib/registry:Z \
  -v /data/registry/certs:/certs:Z \
  -v /data/registry/auth:/auth:Z \
  -e REGISTRY_HTTP_ADDR=0.0.0.0:443 \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/tls.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/tls.key \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM=mirror \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  -e REGISTRY_STORAGE_DELETE_ENABLED=true \
  docker.io/library/registry:2
ExecStop=/usr/bin/podman stop mirror-registry

[Install]
WantedBy=multi-user.target
```

Start it:

```bash
systemctl daemon-reload
systemctl enable --now mirror-registry
```

!!! note "Why `--network host`"
    With a published port (`-p 443:443`), Podman forwards traffic to the container before the host firewall sees it, so the rule in Step 5 would not apply. On the host network the firewall rule decides who reaches port 443.

## Step 5: Allow only the cluster

Accept port 443 only from the egress address of the cluster nodes:

```bash
systemctl enable --now firewalld
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="198.51.100.20/32" port port="443" protocol="tcp" accept'
firewall-cmd --reload
```

- Do not add the `https` service to the zone: it would open the port to everyone.
- The mirroring tools run on the mirror host itself and reach the registry locally, so they are not affected.
- The rule only works if the mirror host sees the real client address. If a load balancer in front of the host replaces the client address with its own, restrict access on that load balancer.

## Step 6: Verify

On the mirror host:

```bash
cd /data/registry/certs

# 401: the registry is up and asks for a login
curl -s -o /dev/null -w '%{http_code}\n' --cacert ca.crt https://127.0.0.1/v2/

# 200: the login works
curl -s -o /dev/null -w '%{http_code}\n' --cacert ca.crt \
  -u mirror:"$(cat /data/registry/auth/password)" https://127.0.0.1/v2/
```

!!! note
    The check against `127.0.0.1` verifies the certificate only if `IP:127.0.0.1` is in `subjectAltName`. Add it in Step 2, or pass `-k` for this local check.

From a machine behind the cluster's egress address, with a copy of `ca.crt`:

```bash
curl -s -o /dev/null -w '%{http_code}\n' --cacert ca.crt https://192.0.2.10/v2/
```

| Result | Meaning |
|---|---|
| `401` | Correct: the registry is reachable and the certificate is trusted |
| `000` with a certificate error | The address is missing from `subjectAltName`, or the wrong `ca.crt` is used |
| `000` with a timeout | Port 443 is not open for this source address |

From any other network the same request must time out.

## What you hand to the installation

| Item | Where it is | Used for |
|---|---|---|
| Registry address | `192.0.2.10:443` or `mirror.example.com:443` | Mirror configuration of the cluster |
| CA certificate | `/data/registry/certs/ca.crt` | Trusted CA bundle of the cluster |
| Login | user `mirror`, password in `/data/registry/auth/password` | Pull secret of the cluster |

## Maintenance

- **More space:** add a volume, then `pvcreate`, `vgextend data`, `lvextend -l +100%FREE /dev/data/data` and `xfs_growfs /data`.
- **New certificate:** repeat the last two `openssl` commands of Step 2, then `systemctl restart mirror-registry`. The CA stays the same, so the cluster keeps trusting the registry.
- **Logs:** `journalctl -u mirror-registry`.

## What's next

- Filling the mirror with the OpenShift release, the operators and the SCO components: TBD, this page will link to it.
- [Private Certificate Authority](private-ca.md) - Trust your own CA on the cluster
- [Prerequisites](prerequisites.md) - What an installation needs
