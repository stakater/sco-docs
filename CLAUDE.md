@AGENTS.md

# Working in sco-docs

`AGENTS.md` holds the authoring rules (audience, abstraction principle, how-to template, terminology). This file adds the spelling rule, the role model the pages are written around, and the CI behaviour that is easy to trip over.

## Spelling: the claim is the source of truth

Spell a word the way the API spells it. The kinds, fields, claim names and API groups (`Organization`, `OrganizationAdministrator`, `organizations.infrastructure.stakater.com`) use the American spelling, so:

- **Pages about organization-level objects** (the `Organization` claim, `OrganizationAdministrator`, organization settings, organization administration) use `organization` in prose, headings, nav titles and **file names** (`organization-settings.md`, not `organisation-settings.md`). New and rewritten pages follow this.
- **One spelling per file.** LanguageTool runs in CI (reviewdog comments `EN_WORD_COHERENCY`) and flags a file that mixes `organization` and `organisation`. Code spans and command lines are checked too.
- **Older pages are written in British English** (`organisation`). When you edit one, do not introduce the other spelling. In a link or sentence you add to such a page, reword to avoid the word (for example "Add an Administrator") instead of mixing.
- `AGENTS.md` sets UK English ("organisation") in its style conventions and terminology table. For pages covered by the first bullet, the claim's spelling wins over that default. Everywhere else the `AGENTS.md` default stands.

## Roles: who owns what

Three kinds of people work on the platform. Write each page from the point of view of the role it is for, and say which role a step belongs to.

| | Platform provider | Organization administrator | Project user |
|---|---|---|---|
| Owns | The `Organization` claim and what it switches on | The organization's people, administrators, projects and project access | The services in the projects they can access |
| Acts through | `Organization` claim on the hosting cluster | `User`, `Group`, `OrganizationAdministrator`, `Project` claims | Service claims in their project (`VirtualMachine`, `S3Bucket`, `Postgres`, ...) |
| Cannot | Does not manage day-to-day access | Change organization settings, or turn the mesh or the Vault on or off | Change a project's `access` list |

Details that pages must keep consistent:

- **Provider settings** (`spec.parameters` of the `Organization` claim): `adminEmail`, `mesh.enabled` / `gatewayEnabled` / names, `bao.enabled` / `name`, `audit.enabled`, `authzRelay.enabled`, `customerAdmin.mode`, `externalNetworks`, `access`, `support.*`. The mesh only exists on a hub that runs the platform mesh. The provider stays responsible for the organization's mesh and Vault.
- **First administrator.** `adminEmail` names them. The platform creates a `User` named `initial-admin` and an `OrganizationAdministrator` named `initial-administrator` in the `default` namespace of the organization, once. When `status.admin.bootstrapped` is `true` they belong to the organization and the platform no longer touches them. Organizations created on older releases have no such claims.
- **More administrators.** An organization administrator adds them with an `OrganizationAdministrator` claim. Document `users` only. Groups in this claim are not implemented properly (only users are synced), so do not document `groups`.
- **What the role grants.** Platform services admin, read access to the usage data of every project, organization access, and the administrator role in the organization's Vault (including reading technical-user credentials).
- **Projects.** Only organization administrators create projects and change `access[]`. Project roles are in `cloud-user-guide/projects/creating-projects.md`. Mesh and virtual machine access (SSH, RDP) goes to **groups** with the `compute-user`, `admin` or `cluster-admin` role, not to users listed by name.
- **Project users** create services in their project and connect to them over the mesh or through the Vault. They never see the hosting cluster, workspaces or the identity provider by those names (see the abstraction principle in `AGENTS.md`).

Where the role model is documented: `cloud-user-guide/organization-administration.md` (overview), `service-provider-guide/organizations/organization-settings.md` (provider), `how-to-guides/user/add-organization-administrator.md` and `api-reference/public-apis/iam-organization-administrator.md` (claim).

## Nothing specific to our clusters or customers

sco-docs is public documentation. Never put anything specific to a cluster, organization or customer of ours into a page, a nav title, a commit message, a PR title or description, or a screenshot.

- **Do not use:** real cluster names or hostnames (`eu-1`, `eu-3`, API server addresses), real organization, project or workspace names, real user names or email addresses, tenant or customer names, ticket numbers (`SA-1234`), internal PR or repository links, internal tool names, IDs (workspace, support organization, account) and credentials or tokens, whether in prose, examples, command output or error text.
- **Document the implementation change, not where we saw it.** Say what the platform does, what a field means and how to verify it. "On a hub that runs the platform mesh" is right. "On eu-3 we saw..." is not.
- **Examples use invented values.** Use the fictional ACME Corp (`acme-corp`, `maria@acmecorp.example.com`, `jamal@acmecorp.example.com`) and `*.example.com` hosts, as the existing pages do. Pick a random-looking value for IDs, never one copied from a real resource.
- **Captured output is rewritten.** When you verify against a running hub, replace every name, ID and address in the command output before it goes into a page. Sample output is typical, not pasted.
- **Check before you push.** Search the diff for the cluster names, the organizations we run, our email domain and ticket patterns (`SA-[0-9]`), and read the PR body and commit messages for the same.

## Keep the docs in step with the compositions

Documented behaviour comes from the compositions repo. When a composition change alters something these docs describe (a parameter, a default, a status field, what a role grants), update the docs after the change reaches users, which is when the `KubeStackConfig` / `KubeStackPlus` pin is bumped with it, not when the composition PR merges. Check the claim's schema and a running hub before you write; do not copy from a PR description. See the matching rule in the compositions repo `CLAUDE.md`.

## CI

- **markdown_lint:** ordered lists number every item `1.` (style 1/1/1). Do not run `1. 2. 3.`.
- **link_check, spell_check, style_check:** every relative link must resolve. LanguageTool findings arrive as PR review comments.
- **docs-target:** a bot comment on each PR asks for exactly one box to be ticked ("Sync to latest docs" or "Dev only"). Leave it to the author.
- New pages go in the `nav:` of `theme_override/mkdocs.yml`; a page that is not listed there is not reachable from the site.
