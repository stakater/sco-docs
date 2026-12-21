# Organisation Identity

Each SCO organisation has a fully isolated identity space — its own users, groups, authentication flows, and SSO configuration. This isolation is enforced at the platform level: users in one organisation cannot see or access resources in another.

Identity infrastructure is provisioned automatically when an organisation is created and removed when the organisation is deleted. Platform providers do not manage identity components directly — all configuration is applied through the SCO platform.

---

## What Gets Provisioned Automatically

When an `Organization` claim is created, the platform provisions:

- An isolated identity realm for the organisation
- An initial administrator account for the `adminEmail` address, with a temporary password. The platform does not email it: the password is in the claim's status, and you hand it over yourself (see [the creation guide](creating-organizations.md#step-3-hand-over-to-the-organization-administrator)).
- A KCP workspace authentication configuration scoped to the organisation's realm
- Default authentication flows and session policies

Organisation administrators can then manage users and groups using the SCO IAM API.

---

## Managing Users and Groups

Routine user and group management uses the SCO IAM API — no direct access to the identity infrastructure is needed.

```bash
# Create a user
kubectl apply -f - <<EOF
apiVersion: iam.cloud.stakater.com/v1
kind: User
metadata:
  name: alice
spec:
  parameters:
    username: alice
    email: alice@acmecorp.example.com
    firstName: Alice
    lastName: Smith
EOF

# Create a group
kubectl apply -f - <<EOF
apiVersion: iam.cloud.stakater.com/v1
kind: Group
metadata:
  name: platform-engineers
spec:
  parameters:
    members:
      - alice@acmecorp.example.com
EOF
```

See [Create IAM User](../../how-to-guides/user/create-iam-user.md) and [Create IAM Group](../../how-to-guides/user/create-iam-group.md) for full guides.

---

## Company Identity Providers

An organisation can let its people sign in with the identity provider their company already uses, such as `Okta` or Microsoft `Entra` ID. Users of the email domains it lists then sign in through it, and the platform creates their account at their first sign-in.

Organisation administrators connect it themselves, with an `IdentityProvider` claim (`iam.cloud.stakater.com/v1`). They keep the client ID and client secret in the organisation's Vault. You do not receive the client secret, and you do not set up the identity provider yourself. See [How to Connect Your Company Identity Provider](../../how-to-guides/user/connect-identity-provider.md).

- Only OpenID Connect (OIDC) identity providers can be connected. SAML and LDAP are not offered through the platform API.
- The claim reads the client credentials from the organisation's Vault. Keep the Vault on (`bao.enabled`, the default) for an organisation that connects an identity provider.
- Users who had a password before keep signing in with it. The platform does not move them to the identity provider. If the organisation administrator asks you to move them, contact Stakater support.

!!! note
    Users created with `User` claims keep signing in with their password, next to the users who sign in through a company identity provider.

---

## Authentication Policy

Default authentication policies applied to every organisation include:

- Password complexity and minimum length requirements
- Brute force protection with configurable lockout thresholds
- Configurable session idle and maximum lifetime
- Multi-factor authentication (can be required per group or globally)

Authentication policy customisation is handled at the platform level. Contact the platform team to adjust policies for a specific organisation.

---

## What's Next?

- [Creating Organisations](creating-organizations.md) — Provision a new organisation
- [Create IAM User](../../how-to-guides/user/create-iam-user.md) — User management how-to
- [Create IAM Group](../../how-to-guides/user/create-iam-group.md) — Group management how-to
- [Connect Your Company Identity Provider](../../how-to-guides/user/connect-identity-provider.md) — How organisation administrators connect it
- [Keycloak Integration](../../integrations/keycloak.md) — Architecture reference for platform operators
