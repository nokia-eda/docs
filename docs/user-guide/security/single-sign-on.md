# Single-sign on (SSO) with OIDC brokering

Nokia EDA uses Keycloak as its identity server. This topic explains how to configure OpenID Connect (OIDC) identity brokering in Keycloak so users can sign in through an external identity provider (IdP).

/// admonition | Note
    type: subtle-note

SAML brokering is configurable in Keycloak, but is not documented or supported by the EDA team.

///

## Overview

When brokering is enabled, the EDA login page displays a button for the enabled IdP. Users authenticate at the external IdP; Keycloak completes the OIDC authorization-code flow and creates or links a federated user.

-{{image(url="../graphics/keycloak-login-idp.png", title="EDA log in screen with external identity providers", shadow=true, padding=20)}}-

The upstream IdP must expose HTTPS OIDC endpoints with trusted TLS. The EDA identity server (Keycloak pod) must reach the external IdP over HTTPS for broker operations (for example, token exchange, JWKS signature validation, and discovery or user info URLs, if you configure them). End-user browsers are redirected to the IdP separately; the IdP does not need inbound access to EDA for a standard authorization-code login.

-{{image(url="../graphics/sso-oidc-brokering-sequence.png", title="Log in sequence with OIDC identity brokering", shadow=true, padding=20)}}-

The following sections describe how to configure OIDC brokering using one of the following IdPs:

- Microsoft Entra ID
- An external Keycloak server

These IdPs are documented as examples. Other OIDC IdPs may be used.

/// admonition | EDA admin API support
    type: subtle-note
Configure the OIDC broker through the Keycloak Admin Console or Admin REST API (Proxied through the EDA API server on path `/core/proxy/v1/identity`). EDA does not expose an API to create or update an identity provider.

///

## Prerequisites

- EDA external base URL: `https://<domain>:<port>` (the URL users use for the UI and API).
- Admin access to Keycloak realm **`eda`** (Admin Console or Admin REST through `/core/proxy/v1/identity`).
- Admin access to the external IdP (External Keycloak or Entra app registration).
- To map IdP claims to EDA user groups, create the EDA user groups first.
- Prepare required URLs. Replace `<domain>`, `<port>`, and `<idp-alias>` with your values. Choose `<idp-alias>` when you add the provider in realm `eda`; it must match the broker segment in the redirect URI.

    | Purpose | URL |
    | --------- | ----- |
    | Identity base | `https://<domain>:<port>/core/proxy/v1/identity` |
    | Keycloak Admin Console (realm `eda`) | `https://<domain>:<port>/core/proxy/v1/identity/admin/master/console/#/eda/identity-providers` |
    | Broker redirect URI (register on upstream client) | `https://<domain>:<port>/core/proxy/v1/identity/realms/eda/broker/<idp-alias>/endpoint` |

    After you save the IdP in Keycloak, confirm that the upstream client’s redirect URI matches the broker redirect URI exactly: scheme, host, port, path, and alias.

### Configuring trust for the upstream IdP TLS certificate

If the IdP uses a public CA (typical for Microsoft Entra and many hosted Keycloak deployments), no extra trust configuration is required on EDA.

If the IdP uses a private CA, add the CA certificate to the EDA external trust bundle so the EDA Keycloak server trusts the IdP HTTPS connection. See [Certificate management](./certificate-management.md#adding-certificates-to-the-bundle) for details.

Wait until the CA appears in `eda-external-trust-bundle` before testing broker login. The the EDA Keycloak server reloads when the mounted bundle changes. If broker login fails immediately after importing a CA, wait for that reload to finish or restart the identity server pod before retesting.

## Configuring an identity provider

### Example A: Microsoft Entra ID

Complete the following tasks to configure Microsoft Entra ID as the IdP.

#### Registering the app

Complete the following steps from the **Microsoft Entra admin center**.

/// html | div.steps

1. Go to **App registrations** → **New registration**.

    - Choose supported account types for your organization (single-tenant is the usual default).
    - **Redirect URI** — type **Web**

        `https://<domain>:<port>/core/proxy/v1/identity/realms/eda/broker/<idp-alias>/endpoint`
        Example alias: `entra`.

2. Record the settings for **Application (client) ID** and **Directory (tenant) ID**.

3. For **Certificates & secrets**, create a **client secret** and copy the value.

4. For **Authentication**, confirm the redirect URI; enable **ID tokens** if the portal offers that option for web redirect flows.

5. Optionally, Configure group or role claims in **Entra**.

    See [Mapping IdP claims to EDA groups](#map-idp-claims-to-eda-user-groups-optional).

6. Configure **API permissions**.

    Microsoft Graph delegated permissions typically include `openid`, `profile`, and `email`. Add permissions for group claims only if your token design requires them.

7. Optionally, configure the `email` claim in the ID token.

    In **Token configuration**, add optional claim `email`, and set an email address for each user (**Users** → user → **Properties** / **contact information**). When both are configured, the `email` claim is included in the ID token and may be used for the EDA user profile. See [Map IdP claims to EDA user profiles](#map-idp-claims-to-eda-user-profiles-optional).

///

#### Configuring EDA Keycloak: Microsoft Entra ID as IdP

/// html | div.steps

1. Add **OpenID Connect v1.0**. Keycloak’s **Microsoft** provider preset is an alternative, if you prefer it. Set the following fields:

    | Field | Value |
    | ------- | -------- |
    | Alias | for example, `entra` (must match the redirect URI path) |
    | Discovery endpoint | `https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration` |
    | Issuer | `https://login.microsoftonline.com/<tenant-id>/v2.0` |
    | Client ID / secret | From the Entra app registration |
    | Default scopes | `openid profile email` |
    | Client authentication | Client secret (post or basic per Keycloak UI) |
    | Validate signatures / JWKS | Enabled |

2. Use your tenant’s **Directory (tenant) ID** for `<tenant-id>`. Multi-tenant apps using `organizations` or `common` in the discovery URL are possible but require an explicit security review; single-tenant is the default recommendation.

    No custom CA import is needed for standard Entra endpoints.

3. Add **identity provider mappers** where needed to map username and email details from the Entra token to EDA Keycloak user attributes. see [Map IdP claims to EDA user profiles](#map-idp-claims-to-eda-user-profiles-optional).

///

#### Verifying the configuration

/// html | div.steps

1. Go to the URL for the Nokia EDA server, in the form of: https://<domain>:<port>, then enter your Entra display name. Complete the Microsoft sign-in and return to EDA.
2. Complete first broker login for new federated users.
3. Confirm session and permissions with a test user in the tenant.

///

#### Troubleshooting (configuration)

| Symptom | Likely cause |
| --------- | ---------------- |
| **AADSTS50011** | Redirect URI mismatch — compare Entra app registration with the broker URL character for character |
| Wrong account or tenant | Discovery URL uses the wrong `<tenant-id>` |
| Missing groups in token | Token configuration, group overage, or app roles not assigned |
| Broker error after Microsoft sign-in | Verify discovery URL, issuer, client secret, and alias in the redirect path |
| Long random **username** | Unusual with Entra if **`preferred_username`** is in the token; may indicate a custom broker config or an older federated user created before broker defaults applied — check **Users** or re-import after fixing mappers |
| First broker login asks for **email** or **name** | Missing email or name importers — for Entra, add **`preferred_username` → `email`** if the ID token has no `email` claim (see below) |
| **Email** mapper has no effect | Entra ID token has no `email` claim — map **`preferred_username` → `email`** or add optional **`email`** claim in Entra token configuration |


### Example B: External Keycloak

Complete the following tasks to configure an external Keycloak server as the IdP.

#### Configuring an external Keycloak server as IdP

From the external **Keycloak Admin Console**, work in the Keycloak realm that will authenticate users.

/// html | div.steps

1. Note the realm **issuer** from OpenID discovery.

    `https://<idp-host>/realms/<realm>/.well-known/openid-configuration`

2. Create a **confidential** OpenID Connect client.
      1. Open **Clients** → **Create client**.
      2. Configure general client settings.
      3. Set the following fields:
        - **Client authentication**: enable
        - **Standard flow**: enable
        - Set valid redirect URIs to `https://<domain>:<port>/core/proxy/v1/identity/realms/eda/broker/<idp-alias>/endpoint`
        - Web origins: enter your EDA origin, or `+` per your security policy

3. Open the client **Credentials** tab and copy the **client ID** and **client secret**.

4. Optional (for group mapping later): configure the client or realm so the ID token or userinfo includes a stable groups claim (for example `groups`). Record the claim name for mapper configuration.

///

#### Configuring EDA Keycloak: external Keycloak as IdP

From the EDA **Keycloak Admin Console**, work in the `eda` realm.

/// html | div.steps

1. Open **Identity providers** → **Add provider** → **OpenID Connect v1.0**.
2. Set the **Alias** field. This value must match `<idp-alias>` in the redirect URI, for example, `corp-keycloak`.
3. Set the **Display name** field. This value is the label that appears on the EDA login page.
4. Set the **Discovery endpoint** field. Paste the upstream discovery URL. Alternatively, expand **Show metadata** and manually set the following fields:

    - Authorization URL
    - Token URL
    - User info URL (if used)
    - JWKS URL
    - Issuer

5. Set the **Client ID** and **Client secret** fields with the values from the upstream client.
6. Set the **Client authentication** field, typically the value for **Client secret sent as post** (match what the upstream client expects).
7. Enable the **Validate signatures** and **Use JWKS URL** fields.
8. Enable **Trust email** if you rely on IdP email for account linking.
9. Set **First login flow** to `first broker login` (the EDA realm default).
10. Save.
11. Add **identity provider mappers** for username, email, and name. This step is optional, but recommended; for instructions, see [Map IdP claims to EDA user profiles](#map-idp-claims-to-eda-user-profiles-optional).

///

#### Verifying the configuration

/// html | div.steps

1. Open the EDA login page and confirm that the new IdP button appears.
2. Sign in with an upstream user. If prompted, complete **first broker login** (link or create account).
3. Confirm you have a working EDA session (UI and API as applicable).
4. In the Keycloak Admin Console, under **Identity providers**, confirm the provider appears. When `api_server_identityproviders` is enabled in your release, `GET /core/admin/identityproviders` should also list the alias.

///

#### Troubleshooting

| Symptom | Likely cause |
| --------- | ---------------- |
| Discovery or token step fails | Wrong discovery URL or issuer, wrong hostname, or missing upstream CA in `eda-external-trust-bundle` |
| `Invalid redirect_uri` at upstream IdP | Redirect URI mismatch (scheme, port, path, or alias) |
| Login loop or generic broker error | Clock skew, wrong issuer, JWKS URL, or client secret |
| User signs in but has no EDA permissions | No EDA group membership; assign groups or configure claim-to-group mappers |
| Long random **username** after broker login | No username mapper; Keycloak used the OIDC `sub` claim — add profile mappers (see below) |
| First broker login prompts for **email** or **name** | Missing attribute importers; realm `eda` requires those fields — add profile mappers (see below) |

## Map IdP claims to EDA user profiles (Optional)

On first broker login, EDA Keycloak creates a user in realm `eda` and links the external identity. The EDA user profile requires `email`, `firstName`, and `lastName` attributes for normal users. It is recommended to create **identity provider mappers** to automatically apply attributes to the created EDA users. 

Without mappers, Keycloak may leave `email` or name attributes empty, so the first IdP login flow prompts users to type them manually.

Configure mappers in the EDA **Keycloak Admin Console**:

/// html | div.steps

1. Navigate to Realm **`eda`** → **Identity providers** → `{provider name}` → **Mappers** → **Add mapper**.

2. Select mapper type **Attribute importer**

3. Specify a **Claim** (name of a claim in the IdP token) and the corresponding **User Attribute Name** (e.g. `username`, `email`, `firstName`, `lastName`)

///

Enable **Trust Email** if you want Keycloak to treat imported email as verified (recommended when the IdP is authoritative):

/// html | div.steps

1. Navigate to Realm **`eda`** → **Identity providers** → `{provider name}` → **Settings**

2. Enable **Trust Email**

3. **Save**

///

**New** broker logins should skip manual profile prompts when the required claims are present or mapped. Users already created during testing keep their stored username and email until you edit them, or delete the federated user and sign in again after mappers exist.

/// admonition | Default username mappers
    type: subtle-note

The Keycloak OIDC broker typically sets `username` from the `preferred_username` or `sub` claim by default. You usually **do not** need a **`preferred_username` → `username`** attribute mapper for Microsoft Entra IdP.

///

### Microsoft Entra ID

Recommended **attribute importers** for Entra IdP:

| Token claim | User attribute | Notes |
| ------------- | ---------------- | -------- |
| `preferred_username` | `email` | Recommended when the ID token has no `email` claim. |
| `email` | `email` | Used when optional claim `email` is in the ID token.<br>Prefer this over **`preferred_username` → `email`** when the claim is present.[^1] |
| `given_name` | `firstName` | If only `name` claim (e.g. "John Doe") is present in the Entra token, add `given_name` optional claim on the user and app registration. |
| `family_name` | `lastName` | If only `name` claim (e.g. "John Doe") is present in the Entra token, add `family_name` optional claim on the user and app registration. |

/// admonition | Inspect Entra ID token claims
    type: subtle-note

To inspect Entra ID token claims: register redirect URI `https://jwt.ms` on the app (test only), then open an authorize URL with `response_type=id_token`, `scope=openid profile email`, and `redirect_uri=https://jwt.ms` (see Microsoft OIDC documentation for the full authorize URL pattern).

///

### External Keycloak

Recommended **attribute importers** for an external Keycloak IdP:

| Token claim | User attribute |
| ------------- | ---------------- |
| `preferred_username` | `email` |
| `email` | `email` |
| `given_name` | `firstName` |
| `family_name` | `lastName` |

Configuration of the external Keycloak claims is outside the scope of this document.

## Map IdP claims to EDA user groups (Optional)

IdP claim values can be mapped to EDA user groups so brokered users automatically receive the relevant permissions on the EDA cluster. The IdP must emit group (or role) claims in the brokered token first; EDA and Keycloak cannot infer group membership without a claim.

Alternatively, an EDA system administrator can manually assign users to EDA user groups after the user has signed in via the IdP.

### Microsoft Entra ID claims

Entra does **not** add group membership or app roles to ID or access tokens by default. Configure the app registration in Entra ID before creating group mappers.

#### Recommended: app roles and the `roles` claim

Define **App roles** on the broker app (for example `eda_admin`), assign users or groups under the app’s **Enterprise application** → **Users and groups**, and add optional claim **`roles`** on the **ID** token in **Token configuration**. Role values in the token are short stable strings you choose, which map cleanly to EDA **`idpGroup`** (with **`claimPath`** `roles`). This avoids group object IDs, group overage, and large `groups` arrays.

#### Alternative: security groups and the `groups` claim

/// html | div.steps

1. Navigate to **Entra ID** → **App registrations** → `<your broker app>` → **Token configuration** → **Add optional claim**.
2. For app roles (recommended), create roles under **App roles**, assign principals on the enterprise application, then add optional claim **`roles`** on the **ID** token. Skip to [Confirm claims](#confirm-claim).
3. For groups, choose claim **`groups`**. Select token type **ID** (typical for Keycloak OIDC broker mappers) and/or **Access** and choose the group flavor:

    - **Security groups** — all security groups the user belongs to (subject to overage limits).
    - **Groups assigned to the application** — only groups assigned to this app’s enterprise application (often preferable).
  
4. Click **Save**.
5. Add users to the relevant **Groups** or role assignments in Entra.

    /// admonition | Group claims
            type: subtle-note

    Groups claims: With the usual **Group ID** format, each entry in the **`groups`** claim is the Entra **group object ID** (a UUID), not the group’s display name. Copy the UUID from [jwt.ms](https://jwt.ms) or the group’s **Object ID** in Entra when setting EDA **`idpGroup`**. Some tenants can emit group names instead; always match whatever string appears in the token. For most EDA deployments, **app roles** mapped into the **`roles`** claim are easier to operate and document than UUID-based **`groups`** claims.

    ///

6. <span id="confirm-claim"></span>Confirm claims with [jwt.ms](https://jwt.ms) (test redirect URI `https://jwt.ms`, `response_type=id_token`, `scope=openid profile email`) or your usual token inspection flow. Look for **`roles`** (app roles) or a **`groups`** array.

///

#### Group overage

If a user belongs to many groups, Entra may omit the `groups` list and emit **`_claim_names`** / **`_claim_sources`** instead. EDA claim-to-group mappers cannot match until you reduce groups, use **Groups assigned to the application**, or switch to **app roles** and the **`roles`** claim.

Set each EDA mapper’s **`idpGroup`** to the **exact string** that appears in the token (for example a group object ID or role name), and **`claimPath`** to the claim name (`groups`, `roles`, etc.).

### External Keycloak claims

Configure the External Keycloak so the ID token includes a claim containing the user's groups (or roles). This is typically configured using a protocol mapper or group membership mapper. Detailed configuration of the external Keycloak claims is outside the scope of this document.

Record the claim name and values for configuring group mappers on the EDA Keycloak.

### EDA Keycloak claim to group mappers

/// html | div.steps

1. Create EDA groups through the Nokia EDA UI or API.
2. From the EDA Keycloak **Admin Console**, navigate to **Keycloak Realm **`eda`**** → **Identity providers** → your OIDC provider → **Mappers** → **Create**.
3. Set **Mapper type:** to **Advanced Claim to Group** (`oidc-advanced-group-idp-mapper`).
4. One mapper per IdP claim value → EDA group pair. Set the following.
   - **Sync mode override:** **`force`** (recommended) refreshes membership on each broker login when claims change; **`import`** applies only when the federated user is first created.
   - **Group:** target EDA group (path `/group-name`).
   - **Claims:** **Key** = claim path (`groups`, `roles`, custom or nested such as `idp.group`); **Value** = exact token string (Entra **`groups`** entries are usually group object IDs).
   - **Are claim values regex:** Off unless you use regex intentionally.
5. Save.
   Users sign in again through the IdP to apply membership.

///

/// admonition | Note
    type: subtle-note

**Hardcoded group:** mapper type **Hardcoded group** (`oidc-hardcoded-group-idp-mapper`) joins **every** broker user to one EDA group regardless of claims.
///

## Removing SSO brokering

/// html | div.steps

1. In the Keycloak realm `eda`, delete the identity provider (or disable it). Keycloak removes associated IdP mappers.
2. Remove claim-to-group mappers in Keycloak if you created any. When `api_server_idp_groupmappers` is enabled in your release, you can delete EDA-managed mappers via the API instead.
3. Remove the external CA ConfigMap if you added one for a private IdP CA.

///

/// admonition | Note
    type: subtle-note

    Deleting an IdP does not remove EDA group memberships users already received; it only stops future broker logins through that IdP.

///

[^1]: Entra often sends a `preferred_username` (the user’s UPN, for example `eda-test@contoso.onmicrosoft.com`) claim, but not `email`. To include `email` claim in the token, configure Entra with optional claim `email` on the app and set an email address for the user.<br>The attribute importer **`email` → `email`** alone does nothing if the claim is missing; **`preferred_username` → `email`** mapping covers the common case where only `preferred_username` is present.