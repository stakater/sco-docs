# Docs screenshots — automated capture

Live SCO Console screenshots for these docs, captured with browser-runner.

Console images are not referenced by path. Each one is a `{{ screenshot: <name> }}`
directive standing in for the image path, so the page keeps its own alt text:

```markdown
![The dashboard showing the organisation summary]({{ screenshot: dashboard-org-stats }})
```

Why a directive rather than the path: a path can silently render a stale file and
nothing notices. A directive can only resolve to an image captured for it, and an
unresolved one fails the build.

## Layout

```
screenshots/
  flows/             # one browser-runner YAML per docs page
  captured/          # capture output, committed — what the directives resolve to
  baseline/          # the previous hand-taken images, kept for diffing only
  config.env         # checked-in config: console URL, org, resource plurals
  .env.example       # template for .env — credentials only
  inject.py          # --check gate; can also resolve directives on disk
  mkdocs_hook.py     # resolves directives during mkdocs build (in memory)
```

`captured/` is the only source. Nothing falls back to `baseline/`, because falling
back would publish a stale screenshot — the failure this exists to prevent.

## Running

Copy `.env.example` to `.env` and fill in the credentials, then:

```sh
make screenshots                       # every flow
make screenshots-one FLOW=resources    # just flows/resources.yaml
```

The capture script itself comes from `stakater/.github`. `make` downloads it into
`makefiles/`, which is gitignored, at the ref pinned in the Makefile.

The flows are read-only: they open list, detail and create views but never submit, so
there is nothing to seed or tear down.

`python3 screenshots/inject.py --check` reports any directive that fails to resolve,
plus any capture no page uses. It writes nothing, so it is the gate to run in CI.

## Image standard

**2560 x 1600** — a `1280x800` viewport at `deviceScaleFactor: 2`, light theme, set in
the `viewport:` block of every flow so all captures come out the same size.

## Flows and the images they produce

| Flow | Docs page | Images |
|---|---|---|
| `login` | `accessing-the-console.md`, `dashboard.md`, `overview.md`, `logging-in.md` | `login-org-slug`, `dashboard-org-stats`, `sidebar-resources`, `user-menu` |
| `projects` | `projects.md`, `create-project.md`, `deploy-first-app.md` | `project-list`, `project-create`, `project-create-filled`, `project-detail` |
| `resources` | `resources.md`, `overview.md` | `resource-list`, `resource-detail`, `create-form-standard`, `resource-detail-1`, `detail-advanced` |
| `iam` | `create-iam-user.md`, `create-iam-group.md`, `managing-users.md` | `iam-users-list`, `iam-user-create`, `iam-group-create`, `iam-group-create-members`, `iam-group-detail` |
| `mesh` | `create-mesh.md` | `mesh-list`, `mesh-create`, `mesh-detail` |
| `clusters` | `provision-openshift-cluster.md`, `connect-to-openshift-cluster.md` | `cluster-list`, `cluster-create-standard`, `cluster-create-advanced`, `cluster-detail`, `cluster-detail-advanced` |
| `s3` | `create-s3-bucket.md` | `s3-create`, `s3-list`, `s3-detail` |
| `vm` | `provision-virtual-machine.md` | `vm-create-standard`, `vm-create-advanced`, `vm-list`, `vm-detail` |
| `postgres` | `create-postgres.md` | `postgres-create`, `postgres-create-advanced`, `postgres-list`, `postgres-detail` |
| `vault` | `access-vault.md` | `vault-list`, `vault-detail` |
| `idp` | `connect-identity-provider.md` | `idp-create`, `idp-create-credentials` |
| `windows-vm` | `provision-windows-virtual-machine.md` | `windows-vm-create`, `windows-vm-list`, `windows-vm-detail` |

`login-org-slug`, `user-menu`, `iam-users-list`, `create-form-standard`, `sidebar-resources`, `project-create-filled`, `cluster-list`, `cluster-detail` and `mesh-detail` are each referenced by two pages, and `dashboard-org-stats` by three.

The `iam`, `mesh` and `clusters` flows cover how-to guides rather than console pages, so
they carry a console section into a `kubectl`-first guide. They are still read-only: a
create form is opened and filled, never submitted. Filling matters on those three pages
because the fields the guide is about — a members list, a private networking mode, an
access-group row — are not text boxes, and an empty form does not show a reader what
they are aiming at.

The flows lean on the packs in browser-runner (`login`, `open-resource-list`,
`open-resource-create`, `open-resource-detail`, `expand-sidebar-group`,
`set-complexity-mode`, `fill-array-field`), so a page's flow is mostly navigation intent
rather than selectors. Anything the packs cannot express — opening the account menu,
framing a below-the-fold section — is a step in the flow itself.

The resource packs take a `plural`, not a resource type, because the console resolves
`/<plural>` from the OpenAPI spec alone: one generic route renders list, create and
detail for everything in it. Covering a new resource is therefore a new flow plus a
plural in `config.env`, not new packs — that is why these six flows need only three
selectors between them.

The complexity mode persists in `localStorage`, so within a flow every Standard shot
must be captured before an Advanced one. The `resources`, `iam` and `clusters` flows all
rely on that ordering; `iam` and `clusters` toggle back to Standard before their detail
shots rather than assume it.

Adding a pack means an image rebuild, since packs are baked into `browser-runner`. To
test one before it merges, point `RUNNER_PACKS` at a browser-runner checkout, and it is
mounted over the image's copy:

```sh
RUNNER_PACKS=~/src/browser-runner/src/packs make screenshots-one FLOW=iam
```

## What the environment needs

The flows create nothing, but they do need somewhere to point and something to show:

- a **running console** at `CONSOLE_URL`, reachable from wherever the capture runs.
  Every flow declares it under `requires.reachable`, so an unreachable URL fails before
  the browser starts rather than mid-capture.
- an **existing user** with access to the `CONSOLE_ORG` organisation. The flows never
  create an account: credentials come from `CONSOLE_USER` / `CONSOLE_PASSWORD` in
  `screenshots/.env` locally, and from repo secrets of the same names in CI. What that
  user can see is what gets published, so it needs read access to every resource these
  pages document.
- an organisation with at least one project
- at least one row in each resource list they open (`DOCS_VM_PLURAL`,
  `DOCS_PROJECT_PLURAL`, `DOCS_USER_PLURAL`, `DOCS_MESH_PLURAL`) — an empty list renders
  an empty state and no table, which fails the capture rather than publishing a
  screenshot of "No <resources>"
- the project named in `DOCS_PROJECT_NAME`, Ready, for the project detail shot
- the resource named in `DOCS_VM_NAME`, used for the detail, delete-panel and
  Advanced shots so all three agree
- the bucket named in `DOCS_S3_NAME`, Ready, created through the console in the same
  project as the other seeds
- the database named in `DOCS_POSTGRES_NAME`, Ready, created through the console
- the Vault named in `DOCS_VAULT_NAME`, Ready. It is the Vault the organization
  provisions for itself, `<org>-default-bao`. Cloud users cannot create another, so no flow opens the create form.
- the same for `DOCS_GROUP_NAME` and `DOCS_MESH_NAME`, both provisioned out of band and
  long-lived; no flow creates them. The group must have members, and those members must
  exist as users — which is also what puts rows in the Users list. The group is named
  after the example in the guide it illustrates, so the image and the snippet agree. The
  mesh is the organization's own default Mesh, `<org>-default-mesh`, so the detail image
  shows a different name from the `my-mesh` in the guide's snippet.

- the cluster named in `DOCS_CLUSTER_NAME`, long-lived and at phase Ready, so its detail
  page shows a console URL and API endpoint.

Two images are not captured by `make screenshots`: the signed-in console of that cluster
and its user menu, in `connect-to-openshift-cluster.md`. The cluster is private, so its
console is reachable only over the organization mesh, and a CI runner is not on it.
Those images are static files under `content/how-to-guides/user/images/`
(`hosted-cluster-console.png`, `hosted-cluster-console-user-menu.png`).

Two more static files there are taken by hand, for `create-postgres.md`:
`vault-oidc-sign-in.png` and `vault-database-credentials.png`. They show the web UI of
the Vault, which no flow opens. Retake them by hand when that UI changes.

Keep hand-taken images out of `screenshots/captured/` and link them with a plain path,
not a `{{ screenshot: ... }}` directive: a capture run empties `captured/` before it
starts, so anything a flow does not write is deleted.

Retake them from a device enrolled in the `CONSOLE_ORG` mesh with the flow in
`screenshots/local/`, which `capture.sh` never runs. The container needs the host
network to use the mesh. Leave the tunnel at the default MTU of 1280; if the browser hangs
on the sign-in redirect, see "If Pages Hang or Load Only Partly" in the connect guide:

```sh
mkdir -p /tmp/mesh-shots && chmod 0777 /tmp/mesh-shots
docker run --rm --network host \
  --env-file screenshots/config.env --env-file screenshots/.env \
  -e E2E_ARTIFACTS_DIR=/out -v /tmp/mesh-shots:/out \
  -v "$PWD/screenshots/local/cluster-console.yaml:/etc/e2e/test.yaml:ro" \
  ghcr.io/stakater/browser-runner:latest /etc/e2e/test.yaml
cp /tmp/mesh-shots/hosted-cluster-console*.png content/how-to-guides/user/images/
```

If a future flow does need to create something, `capture.sh` runs `flows/_seed.yaml`
first and `flows/_teardown.yaml` last, ahead of and after everything else. There is no
seed today, and adding one gives up the property that a capture run can be pointed at any
environment without changing it.
