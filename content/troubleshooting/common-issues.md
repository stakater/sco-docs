# Common Issues

Solutions to the most frequently encountered problems in SCO.

---

## Authentication and Access

### "Unable to connect to the server" or kubeconfig errors

**Cause:** Expired token, wrong context, or incorrect server URL.

```bash
kubectl config current-context

# Re-download kubeconfig from the console and set it
export KUBECONFIG=~/.kube/my-project-new.yaml
kubectl cluster-info
```

Clear a cached OIDC token if using `oidc-login`:

```bash
rm -rf ~/.kube/cache/oidc-login/
```

---

### "Forbidden" when applying a claim

**Cause:** Your role in this project doesn't permit creating resources.

**Fix:** Contact your organisation administrator — you need `edit` or `admin` role to create resources.

---

### Cannot log in to the console

**Cause:** Wrong organisation URL, locked account, or SSO misconfiguration.

**Fix:** Ensure you're using the console URL for your specific organisation. If your account is locked after failed attempts, an administrator can unlock it.

---

## Provisioning

### Claim stays in `Provisioning`

**Cause:** A composed resource is failing to reconcile.

```bash
kubectl describe <kind> <name>
# Check Conditions and Events sections
```

Common causes:

- **Quota exceeded** — see below
- **Invalid parameter** — the error message identifies which field
- **Infrastructure capacity** — contact your platform administrator

---

### "Exceeded quota" error

```bash
kubectl describe resourcequota
```

Request a quota increase from your organisation administrator.

---

### Claim stuck deleting

**Cause:** Deletion is ordered — all composed resources must be removed before the claim disappears. This is expected behaviour.

VMs typically delete in under a minute. OpenShift clusters may take 5–10 minutes.

If stuck for more than 15 minutes, contact your platform administrator.

---

### Project deleted but its resources keep running

**Cause:** Projects have deletion protection turned on by default. Deleting a protected project removes the project itself, but the VMs, clusters and other resources in it keep running, and you can no longer see or remove them.

**Fix:** Before you delete a project, turn deletion protection off, then delete it:

```bash
kubectl label project my-project sco/deletion-protection=disabled
kubectl delete project my-project
```

See [Deleting a project](../cloud-user-guide/projects/creating-projects.md#deleting-a-project). If you already deleted a protected project, contact your platform administrator to remove what was left behind.

---

### Project stuck deleting after VMs were removed

**Cause:** Known issue: billing records for deleted VMs are not always cleaned up, and they block the project from finishing its deletion.

**Fix:** Contact your platform administrator.

---

## Virtual Machines

### VM Ready but SSH connection refused

**Cause:** Wrong SSH port, cloud-init still running, wrong IP, or firewall issue.

**Fix:** First check the port. A `connection: public` VM is reached on the port in
`status.vm.servicePort`, which is **not always 22** — VMs created before `22`
became the default are exposed on `22000`, and connecting on `22` to one of those
fails with nothing to explain why.

```bash
kubectl get virtualmachine my-vm -o jsonpath='{.status.vm.servicePort}{"\n"}'
ssh -i ~/.ssh/my-key -p <servicePort> cloud-user@<vm-ip>
```

If the port is right, wait 2–3 minutes after `Ready` for cloud-init to complete,
then retry:

```bash
kubectl get virtualmachine my-vm -o jsonpath='{.status}'
```

A `connection: private` VM has no external address. To reach it from your laptop, set `meshRoute.enabled: true` on the VM and connect over your organisation's Mesh: the Mesh Route opens SSH (`22`), RDP (`3389`) and ICMP to enrolled devices. Use `connection: public` only when the VM must be reachable from the internet.

!!! warning
    SSH over the Mesh Route does not work yet for every project role. If `ssh` over the Mesh times out, see the limitations in [Deploy Your First Application](../how-to-guides/user/deploy-first-app.md).
    <!-- Tracked internally: SA-9273 (SA-9189). Remove this note when fixed. -->

---

### Cloud-init script didn't run

**Cause:** Syntax error in `cloudInit.userData`.

**Fix:** The file must start with `#cloud-config`. Validate your cloud-init YAML before applying.

---

## OpenShift Clusters

### Cluster provisioning taking more than 20 minutes

Hosted cluster provisioning takes 10–25 minutes for first-time setup. Monitor progress:

```bash
kubectl get openshiftcluster my-cluster -w
kubectl describe openshiftcluster my-cluster
```

If no progress after 30 minutes, contact your platform administrator.

---

### Cluster kubeconfig shows empty status

**Cause:** Cluster hasn't finished provisioning yet.

**Fix:** Wait for `Ready: True`, then check status for connection details:

```bash
kubectl get openshiftcluster my-cluster -o jsonpath='{.status}'
```

---

## IAM and Users

### User created but cannot log in

The user cannot sign in, or signs in but every request to the organisation's API returns `401 Unauthorized`.

If every user of the organisation gets the `401`, the cluster most likely cannot reach the sign-in host name. See [Branded URLs: known pitfalls](../installation/branded-urls.md#known-pitfalls).

**Cause:** `enabled` or `emailVerified` not set to `true`.

```bash
kubectl get user alice -o yaml
```

Ensure both fields are `true`. Update the claim and reapply.

---

### User or group never becomes ready

The claim is accepted, but `READY` stays `False`, for every user and group and
for as long as you wait.

```bash
kubectl get user alice
```

**Cause:** On older platform releases a part of the platform's identity configuration is missing. Nothing is wrong with your claim.

**Fix:** Contact your platform administrator. Administrators find the cause and the fix under [Users and groups are created but never become Ready](../installation/scobasic.md#users-and-groups-are-created-but-never-become-ready).

---

### User removed from group but still has access

**Cause:** Token caching — the existing session still carries old group membership.

**Fix:** The user must log out and back in to get a refreshed token. This resolves automatically at next login.

---

## What's Next?

- [Troubleshooting Overview](overview.md) — Layer-by-layer diagnostic approach
- [Provisioning Solutions](../cloud-user-guide/solutions/provisioning-solutions.md) — Provisioning guide
