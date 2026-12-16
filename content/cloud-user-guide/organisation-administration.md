# Organisation Administration

Three kinds of people work on the platform, and each owns a different part of it. This page is for organisation administrators: it says what is yours, what your platform administrator keeps, and what the people in your projects do.

---

## Who Does What

| | Platform administrator | Organisation administrator | Project user |
|---|---|---|---|
| **Is** | The provider that runs the platform | Someone you name for your organisation | Someone you give access to a project |
| **Owns** | The organisation itself and its settings: mesh, Vault, support and the rest | Your organisation's people, administrators, projects and who can access them | The services in the projects they can access |
| **Creates** | The organisation, with its first administrator | Users, groups, more administrators and projects | Virtual machines, buckets, databases and other services |
| **Decides** | Whether your organisation has a mesh and a Vault | Who is in the organisation and what each person can do in each project | What runs in the project, within the role they hold |

The platform administrator sets your organisation up and stays responsible for it. You run it from there.

---

## What Your Platform Administrator Gives You

When your organisation is created, the platform administrator chooses its settings and names the first organisation administrator. You get:

- **An organisation of your own**, with its own users, groups and sign-in. Nobody outside it can see or reach it
- **An organisation mesh**, unless your platform administrator turned it off, so that people and devices can reach your projects' services over a private network (see [Create a Mesh](../how-to-guides/user/create-mesh.md))
- **An organisation Vault**, unless it was turned off, where the platform keeps the credentials of your services (see [Access Your Organisation's Vault](../how-to-guides/user/access-vault.md))
- **A first administrator**: you, or the person who handed it over to you

You cannot change these settings yourself. The mesh and the Vault are not claims you create, and you cannot switch them on or off. If your organisation has no mesh or no Vault and needs one, ask your platform administrator.

---

## What You Own

| Task | How |
|------|-----|
| Add and remove people | [Create an IAM User](../how-to-guides/user/create-iam-user.md), [disable or remove a user](authentication/managing-users.md#disabling-or-removing-a-user) |
| Organise people into teams | [Create an IAM Group](../how-to-guides/user/create-iam-group.md) |
| Make someone else an administrator | [Add an Organisation Administrator](../how-to-guides/user/add-organisation-administrator.md) |
| Create projects | [Creating Projects](projects/creating-projects.md) |
| Decide who can do what in a project | The project's `access` list, see [Project Roles](projects/creating-projects.md#project-roles) |
| Connect your own identity provider | [Connect an Identity Provider](../how-to-guides/user/connect-identity-provider.md) |

Only organisation administrators can create projects and change a project's `access` list. People with a project role cannot change who else has access.

---

## From a New Organisation to a Working Project

1. **Sign in** with the credentials your platform administrator gave you, and change the temporary password. See [Logging In](authentication/logging-in.md).
2. **Add another administrator** so that the organisation never depends on one person. See [Add an Organisation Administrator](../how-to-guides/user/add-organisation-administrator.md).
3. **Add your people**, as users and, if you like, groups. See [Managing Users](authentication/managing-users.md).
4. **Create a project** and list in `access` who can use it and with which role. See [Creating Projects](projects/creating-projects.md).
5. **Hand over to the project users.** They create services in the project with their own roles, for example a [virtual machine](../how-to-guides/user/provision-virtual-machine.md), an [S3 bucket](../how-to-guides/user/create-s3-bucket.md) or a [database](../how-to-guides/user/create-postgres.md), and connect to them. See [Deploy Your First App](../how-to-guides/user/deploy-first-app.md).

---

## Access Over the Mesh and to the Vault

Project roles also decide who can reach what:

- **Mesh and virtual machine access** (SSH, RDP) goes to the groups in a project's `access` list that hold the `compute-user`, `admin` or `cluster-admin` role. People listed by user name only do not get it.
- **Vault access** follows the project: a person can open the project's folder in the Vault when they have access to the project. Organisation administrators additionally hold the administrator role in the Vault.

See [Creating Projects](projects/creating-projects.md#project-roles) and [Access Your Organisation's Vault](../how-to-guides/user/access-vault.md).

!!! tip
    Give access through groups where you can. You then change a team's access in one place, and a new team member only needs to be added to the group.

---

## What's Next?

- [Add an Organisation Administrator](../how-to-guides/user/add-organisation-administrator.md) - Share the role
- [Creating Projects](projects/creating-projects.md) - Create the first project
- [Managing Users](authentication/managing-users.md) - Add and remove people
