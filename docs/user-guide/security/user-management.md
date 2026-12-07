# User management

/// Caution
This page covers access control for the Nokia Event-Driven Automation (EDA) APIs.
Nokia EDA can also be operated via the Kubernetes API. Kubernetes access control should be considered when securing a Nokia EDA deployment.
///

Role-based access control (RBAC) restricts API requests based on the user's role in your organization. Nokia EDA uses the [OAuth 2.0](https://oauth.net/2/) standard for authorization.

Nokia EDA uses [Keycloak](https://www.keycloak.org/) as the OAuth 2.0 identity provider, authenticating users and group membership. The Nokia EDA API server validates request authorization based on the role(s) assigned to the user's group(s). Roles can also be assigned to service accounts to authorize API access for non-human entities.

Common Keycloak administrative actions, including user and user group management, are available via the Nokia EDA API and UI.

## Users and user groups

Nokia EDA users and user groups are stored in Keycloak.

In the Nokia EDA UI, you can find Users and User groups in the **System administration** panel under **USER MANAGEMENT** > **User management**.

/// admonition | Note
    type: subtle-note
Changes to users and user groups are passed through from Nokia EDA to Keycloak. These changes are not processed as Nokia EDA transactions.
///

User passwords set by an administrator can be flagged as temporary; this will prompt the user to change the password on first login. Administrators can also perform password resets, which sends the user an email with a password reset link.

/// admonition | Note
    type: subtle-note
Email server configuration is not exposed in the Nokia EDA API/UI. This must be configured directly in Keycloak.
///

Nokia EDA comes with a default local user called `admin`. The admin user is assigned to the `system-administrator` group.

### Federations

Federations configure users and user group synchronization with remote directories such as OpenLDAP or Active Directory.

Nokia EDA supports:

- The configuration of up to five directories
- LDAP and Active Directory directories
- User synchronization from the directory
- Group synchronization from the directory and user group membership mapping
- Limiting imported users and groups using LDAP filters

Federated users are imported into Keycloak the first time a user logs in or when the user list is read via the Nokia EDA API and UI. Additionally, you can configure periodic sync of created and updated users.

In the Nokia EDA UI, federated users are identified in the **Federated user** field in the users list.

When a federation is configured, system administrators can continue to create local users and groups in Nokia EDA.

The Nokia EDA API server blocks all edits to federated users except for adding or removing the user to local groups. Local changes to federated groups are not supported; federated group membership must be configured on the LDAP server.

/// admonition | Note
    type: subtle-note
Nokia EDA only configures federation providers in Keycloak using unsynchronized mode. This mode imports users and groups into Nokia EDA's Keycloak database, but does not write local changes back to the Lightweight Directory Access Protocol (LDAP) server.
///

The platform **external trust bundle** (`eda-external-trust-bundle`) is used to verify TLS connections to remote directories.
To add a certificate to the bundle, see [Certificate management — Adding certificates to the bundle](./certificate-management.md#adding-certificates-to-the-bundle)

/// admonition | Note
    type: subtle-note

In EDA 26.8 and earlier, remote directory trust bundles were configured in the `ldap-ca-secret` secret. This is no longer supported. If `ldap-ca-secret` is configured in your cluster, add the certificate to the external bundle.
///

### Password policies

The system enforces a password policy for local users. The password policy does not apply to users authenticated from remote directories or service accounts.

The password policy options include password aging rules, password complexity rules, password history, user lockout rules, and optional time-based one-time password (TOTP). An admin user can update the policy settings as needed. The policy also applies to the admin user.

As part of the password policy, you can enable TOTP on the EDA Keycloak instance; by default, TOTP is disabled. If enabled, all users are prompted to set up second-factor authentication using Microsoft Authenticator, Google Authenticator, or other similar authenticator apps at next sign-in. See [Enabling OTP](#enabling-otp-from-the-eda-ui) for additional information.

/// admonition | Note
    type: subtle-note
Nokia recommends that system administrators configure a password policy for production deployments.
///

### User sessions

Keycloak maintains a list of active sessions. Each session is associated with a short-lived access token, and a longer lived refresh token.

Session information includes:

- Username
- Start time
- User's source IP address
- Clients (for example, the Nokia EDA UI)

From the Nokia EDA API and UI, you can:

- View a system-wide list of active sessions
- View a per-user list of active sessions
- Logout a specific session

/// admonition | Note
    type: subtle-note

Session logout prevents the user from using a refresh token to get a new access token. The existing access token remains valid until its expiration time. The default lifespan of the access token is 5 minutes.

///

## Service accounts

Service accounts are non-human identities used by applications, controllers, and automation systems to access Nokia EDA APIs. Unlike user accounts, they do not use a username and password or any interactive login steps such as one-time-password (OTP) or web browser redirect.

A service account is an Oauth client using the [Client Credentials grant type](https://oauth.net/2/grant-types/client-credentials/), typically authenticating with a client id and client secret[^1].
Nokia EDA `ClusterRole` and `Role` resources are assigned directly to the service account for managing permissions.

You can create, edit, and delete these clients, and assign roles to service accounts from the Nokia EDA UI and API.

/// admonition | Note
    type: subtle-note

By default, service accounts do not appear in the [User Sessions](#user-sessions) list.<br>
This is because, as per [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4.3), client credentials grants should not use refresh tokens. Refresh tokens can be enabled per service account in the **Keycloak Admin Console** under advanced options.

///

## Roles

Nokia EDA `ClusterRole` and `Role` resources define permissions for users and for service accounts.

Roles define permissions within a specific namespace, whereas Cluster Role permissions apply to all namespaces.

Non-namespaced Nokia EDA API endpoints can only be enforced by Cluster roles. This includes cluster-wide resources (for example, `LogOutputs`), Nokia EDA administrative APIs, and transaction results. In general, any API that does not specify a namespace in the path or payload is enforced by Cluster roles.

/// admonition | Note
    type: subtle-note
While similar in concept, Nokia EDA `Role` and `ClusterRole` resources are not the same as Kubernetes `Role` and `ClusterRole`.
///

For `ClusterRole` and `Role`, the following rule types are supported:

- **Resource rules**: defined Nokia EDA resource and workflow permissions using Group-Version-Kind (GVK) semantics.
- **Table rules**: defines permissions for queries to EDB.
- **URL rules**: defines permissions for Nokia EDA API endpoints based on their URL path. URL Rule permission is not required for API endpoints which are Resource Rule or Table Rule enforced.
- **Core access items**: defines permissions for access to Nokia EDA platform capabilities that are not associated with a specific EDA resource, or EDB table.

You can assign  `ClusterRole` and `Role` to user groups and to service account clients.

### Resource rules

Resource rules define access to Nokia EDA resources and Nokia EDA workflows. These rules are relevant for resource-aware Nokia EDA API endpoints including:

- `/core/transaction/..`
- `/apps/..`
- `/workflows/..`

A resource rule is defined by the following parameters:

- **API groups**: Identifies the Nokia EDA API groups for the resources controlled by the rule, in the format of `{group}` or `{group}/{version}`.

    An asterisk `*` indicates wildcard of any API group.<br>A `*` wildcard can also be used for the group version, for example, `core.eda.nokia.com/*`. (`core.eda.nokia.com/*` and `core.eda.nokia.com` are equivalent).

- **Resources**: The resource names of the resources controlled by the rule. For example `toponodes`.

    An asterisk `*` indicates wildcard, which means match any resource in the specified API group.

- **Permissions**: Specifies `none`, `read`, `readWrite`, or `readPropose` permissions for the Nokia EDA resources matching the rule.

    `readPropose` allows users to [dry-run](../transactions.md#dry-runs) transactions, create [merge requests](../merge-requests.md), and commit in a branch. It does not allow the user to commit directly to the main Nokia EDA cluster.

*Table: resourceRule behavior for resources*

|                   | Read<br>*(branch and main)* | Dry run<br>*(branch and main)* | Create MR<br>*(branch and main)* | Commit in branch | Commit in main |
| ----------------- | --------------------------- | ------------------------------ | -------------------------------- | ---------------- | -------------- |
| no rule or `none` | 🔴 Deny                     | 🔴 Deny                        | 🔴 Deny                          | 🔴 Deny          | 🔴 Deny        |
| `read`            | 🟢 Allow                    | 🔴 Deny                        | 🔴 Deny                          | 🔴 Deny          | 🔴 Deny        |
| `readPropose`     | 🟢 Allow                    | 🟢 Allow                       | 🟢 Allow                         | 🟢 Allow         | 🔴 Deny        |
| `readWrite`       | 🟢 Allow                    | 🟢 Allow                       | 🟢 Allow                         | 🟢 Allow         | 🟢 Allow       |

/// admonition | Transaction result RBAC
    type: subtle-note

Access to transaction results is based on a user's access to the *input resources* of that transaction:

  - If a user has read permission for **all** the input resources of a transaction, the user can list all changed resources (both input and derived) and view the resource diffs.
  - If a user has read permission for **none** or **some** of the input resources, that user cannot list any derived resources or view their diffs.
  - Access to node configuration diffs requires the `node/config/read` core access item. This is because the Node configuration diff API returns the full node config, and not limited to the scope of the transaction.
  - To revert a transaction, a user must have `readWrite` permission for **all** input resources of the transaction.
  - To restore the Nokia EDA cluster to a specific transaction, a user must have the `transaction/restore` core access item in a `ClusterRole`. Restore is a powerful action which should be limited to trusted administrators.

///

*Table: resourceRule behavior for workflows*

|                   | Read workflow (including logs and artifacts)<br>*(branch and main)* | Run workflow<br>*(branch and main)* | Terminate/delete/ack/nack workflow<br>*(branch and main)*
| ----------------- | --------------------------- | ------------------------------ | ------------------------------ |
| no rule or `none` | 🔴 Deny                     | 🔴 Deny                        | 🔴 Deny                        |
| `read`            | 🟢 Allow                    | 🔴 Deny                        | 🔴 Deny                        |
| `readPropose`     | 🟢 Allow                    | 🔴 Deny                        | 🔴 Deny                        |
| `readWrite`       | 🟢 Allow                    | 🟢 Allow                       | 🟢 Allow                       |


/// admonition | Workflow result RBAC
    type: subtle-note

Access to workflow results is based on the user's access to the *root parent workflow*

For example, a `DeployImage` workflow creates `Ping` subflows during its pre-check and post-check stages. If the user has read permission to the `DeployImage` workflow definition they will be able to read the subflow results even if they do not have access to the `Ping` workflow definition.

///

### Table rules

Table rules are similar to resource rules, except that they are relevant to the API endpoints used for querying the Nokia EDA database (EDB). A table rule is defined by the following parameters:

- **Path**: Specifies the path of the database table for which this rule applies.

    Table rules support wildcarding of the final Nokia EDA path segment (`.*`) or multiple Nokia EDA path segments (`.**`)

- **Permissions**: Specifies `none`, `read`, or `readWrite` permissions for the EDB table.

    `readWrite` access is not relevant for EDA UI and REST API users. This permission is intended for controller applications using [service account](#service-accounts) authentication for internal EDA gRPC services.

/// admonition | Implicit table rules for resource paths
    type: subtle-note
To simplify user access to resource-related dashboards and queries, users are implicitly granted `read` permission to the following paths when they have an equivalent resource rule:

  - `.namespace.resources.cr.{group}.{version}.{kind}.**`
  - `.namespace.node.normal.{group}.{version}.{kind}.**`
  - `.namespace.apps.cr.{group}.{version}.{kind}.**`

///

### URL rules

URL rules define generic enforcement of URL paths exposed by an API server.

- **Path**: Specifies the API URL path to which this rule applies.

    `/*` at the end of the path indicates the final portion of the URL path can be anything, if the prefix matches.

    `/**` at the end of the path indicates that the URL path can be anything if the prefix matches.

- **Permissions**: Specifies `none`, `read`, or `readwrite` permissions for the URL path.

/// admonition | Deprecation notice
    type: note

URL Rules are being replaced by [Core access items](#core-access-items) for APIs that are not resourceRule or tableRule enforced.<br>
In 26.12, the API Server will fall-back to a urlRule permission check for backwards compatibility with existing roles. Fallback is only available for API endpoints that existed in 26.8 and earlier.<br>
In 26.12, URL Rules are still required for the following APIs:

- `/core/store/v1` and all subpaths.
- `/core/topology/v1` and all subpaths.
- EDA HTTP proxies configured with the `inApiServer` authentication type.
- EDA HTTP proxies configured with the `oauthProxy` authentication and `enforceURLRules` set to `true`.

///

### Core access items

Core access item rules define access to Nokia EDA platform capabilities that are not associated with a specific EDA resource, or EDB table.

Core access items use a `{item}/{optional subitem}/{verb}` structure. Examples: `alarm/read`, `transaction/restore`, `aaa/user/write`.

Wildcarding is supported:

- **`*`**: Matches all core item permissions, for example for the `system-administrator` role.
- **`*/read`**: Matches all core item permissions that use the `read` verb.
- **`*/write`**: Matches all core item permissions that use the `write` verb and write-equivalent actions.
- **`{item}/*`**: Matches all permissions under an item, including subitems. A single `*` is recursive. For example, `aaa/*` matches `aaa/user/read`, `aaa/group/write`, and other `aaa` permissions.
- **`{item}/{subitem}/*`**: Matches all permissions for a subresource. For example, `aaa/user/*` matches `aaa/user/read`, `aaa/user/write`, and `aaa/user/resetpassword`.

/// details | List of core access items
    type: text

Namespaced items are applicable to both `Roles` and `ClusterRoles`. Non-namespace items are only applicable to `ClusterRoles`.

**Alarm management**

| Core access item {: .nowrap} | Description | Namespaced |
|---|---|---|
| `alarm/read` | Read access to all alarms, or all alarms in a specific namespace.<br> Includes read permission to EDB table `.namespace.alarms.v1.alarm`| TRUE |
| `alarm/delete` | Delete permission to all alarms, or all alarms in a specific namespace. | TRUE |
| `alarm/acknowledge` | Acknowledge and unacknowledge permission to all alarms, or all alarms in a specific namespace. | TRUE |
| `alarm/suppress` | Suppress and unsuppress permission to all alarms, or all alarms in a specific namespace. | TRUE |

**AI**

| Core access item {: .nowrap} | Description | Namespaced |
|---|---|---|
| `ai/chat` | Access to AskEDA AI chat features.<br>**Note:** Internal requests made by the AskEDA AI assistant is authorized by the user's access token; therefore AskEDA can only access data and perform actions for which the user has permission.<br>**Note:** This permission will not fall back to a urlRule check. | FALSE |

**EDASH**

| Core access item {: .nowrap} | Description | Namespaced |
|---|---|---|
| `edash/connect` | Access to the EDA Shell (EDASH) environment in the EDA UI and API. | FALSE |

**User management**

| Core access item {: .nowrap} | Description | Namespaced |
|---|---|---|
| `aaa/user/read` | Read EDA users. | FALSE |
| `aaa/user/write` | Create, update, or delete EDA users, including group memberships. | FALSE |
| `aaa/user/resetpassword` | Reset a user's password. | FALSE |
| `aaa/group/read` | Read EDA user groups, including associated users and roles. | FALSE |
| `aaa/group/write` | Create, update, or delete EDA user groups, including their members and roles. | FALSE |
| `aaa/federation/read` | Read EDA user federation provider configuration. | FALSE |
| `aaa/federation/write` | Create, update, or delete EDA user federation providers. | FALSE |
| `aaa/federation/test` | Run connection and authentication tests for EDA federation providers. | FALSE |
| `aaa/passwordpolicy/read` | Read the EDA password policy configuration | FALSE |
| `aaa/passwordpolicy/write` | Update the EDA password policy configuration. | FALSE |
| `aaa/session/read` | Read active EDA user sessions. | FALSE |
| `aaa/session/logout` | Delete EDA user sessions. | FALSE |
| `aaa/client/read` | Read EDA service account clients and their roles. | FALSE |
| `aaa/client/write` | Create, update, or delete EDA service account clients. | FALSE |

**Transactions, merge requests, branches, and pipelines**

| Core access item {: .nowrap} | Description | Namespaced |
|---|---|---|
| `transaction/restore` | Perform a transaction restore. | FALSE |
| `mergerequest/delete` | Permanently delete a merge request. | FALSE |
| `branch/merge` | Create a merge request on the main cluster from a branch. | FALSE |
| `branch/rebase` | Rebase a branch from the main cluster. | FALSE |
| `branch/restore` | Restore a branch from the main cluster. | FALSE |
| `pipeline/runners/cancel` | Cancel a running pipeline. | FALSE |

**Node**

| Core access item {: .nowrap} | Description | Namespaced |
|---|---|---|
| `node/config/read` | Read node configuration of all nodes, or all nodes in a specific namespace. This includes node configuration diffs in transaction results. | TRUE |
| `gnoi/file/get` | Allow Workflow Engine proxied gNOI requests for File Get RPC. | TRUE |
| `gnoi/file/put` | Allow Workflow Engine proxied gNOI requests for File Put RPC. | TRUE |
| `gnoi/file/remove` | Allow Workflow Engine proxied gNOI requests for File Remove RPC. | TRUE |
| `gnoi/file/stat` | Allow Workflow Engine proxied gNOI requests for File Stat RPC. | TRUE |
| `gnoi/system/ping` | Allow Workflow Engine proxied gNOI requests for System Ping RPC. | TRUE |
| `gnoi/system/reboot` | Allow Workflow Engine proxied gNOI requests for System Reboot RPC. | TRUE |
| `gnoi/system/switchcontrolprocessor` | Allow Workflow Engine proxied gNOI requests for System SwitchControlProcessor RPC. | TRUE |
| `gnoi/system/traceroute` | Allow Workflow Engine proxied gNOI requests for System TraceRoute RPC. | TRUE |
| `gnoi/all` | Allow Workflow Engine proxied gNOI requests for any gNOI RPC which does not have a specific core access item. | TRUE |

**Other**

| Core access item {: .nowrap} | Description | Namespaced |
|---|---|---|
| `sharedstorage/read` | Read a file or directory from shared user storage. This permission is needed for accessing shared dashboards and navigation panels. | FALSE |
| `sharedstorage/write` | Create, update, or delete files or directories from shared user storage. This permission is needed for publishing dashboards and navigation panels. | FALSE |
| `labels/global/read` | Allows label autocomplete results to include label key/values used by all resources in the cluster. Without this permission, label autocomplete results will only return key/values from resources with the specified GVK+namespace | FALSE |

///

### Multiple rule behavior

Nokia EDA rules are additive. Users are granted the combined permission of all rules in the roles assigned to their user groups. If a request does not match any rule, it is implicitly denied.

The `none` permission acts as an override; these are enforced before other rules.

/// admonition | `None` permission limitations
    type: warning

**Non-namespaced APIs**

A `none` permission in a namespaced `Role` is not enforced for non-namespaced API requests and EQL queries.<br>For example, if a user has:

- `none` permission for `toponodes` resources in an `eda` namespace Role; **and**
- `read` permission for `toponodes` resources in a ClusterRole

GET requests to `/apps/core.eda.nokia.com/v1/namespaces/eda/toponodes` (`eda` namespace) are denied, but GET requests to `/apps/core.eda.nokia.com/v1/toponodes` (all namespaces) are allowed. The all namespaces request includes `toponodes` from the `eda` namespace.

**HTTP proxies with `oauthProxy` authentication type**

EDA HTTP proxies with `oauthProxy` authentication type may enable `enforceURLRules` for role based access control.<br>The OAuth proxy does not support `none` permissions. If a user has both a `read` and `none` permission for a URL, a `GET` request will be allowed.

///

/// admonition | Best-practice recommendations
    type: code-example

Create explicit read/readWrite rules for the resource, table, and URLs required for a role, avoiding wildcard rules where possible. A wildcard gives access to resources that exist today and resources that may exist in the future.

Avoid `none` rules where possible. If resource, table, or URL access is not required for a role, do not include a matching rule for that resource/table/URL (that is, implicit deny). `none` rules are explicit denials. They have priority over permissive rules assigned to the user, including the rules defined in other groups and roles.
///

### Examples

/// details | Default system-administrator `ClusterRole`
    type: code-example

Nokia EDA provides a default `system-administrator` cluster role with the following configuration:

```yaml
apiVersion: core.eda.nokia.com/v1
kind: ClusterRole
metadata:
  name: system-administrator
  namespace: eda-system
spec:
  coreAccessItems:
    - '*'
  description: This is the default administrator role for EDA. It cannot be deleted.
  resourceRules:
    - apiGroups:
        - '*'
      permissions: readWrite
      resources:
        - '*'
  tableRules:
    - path: .**
      permissions: read
  urlRules:
    - path: /**
      permissions: readWrite
```

///

/// details | Example `ClusterRole`
    type: code-example

```yaml
kind: ClusterRole
metadata:
  name: basic
  labels: {}
  annotations: {}
spec:
  description: ''
  resourceRules:
    - apiGroups:
        - core.eda.nokia.com
      permissions: read
      resources:
        - '*'
    - apiGroups:
        - fabrics.eda.nokia.com
      resources:
        - fabrics
      permissions: readWrite
    - apiGroups:
        - fabrics.eda.nokia.com
      resources:
        - '*'
      permissions: read
```

///

/// details | Example `Role`
    type: code-example

```yaml
apiVersion: core.eda.nokia.com
kind: Role
metadata:
  name: ns-admin
  namespace: eda
spec:
  coreAccessItems:
    - '*'
  resourceRules:
    - apiGroups:
        - '*'
      permissions: readWrite
      resources:
        - '*'
  tableRules:
    - path: .**
      permissions: read
  urlRules:
    - path: /**
      permissions: readWrite
```

///

/// details | Example `ClusterRole` - Read-only everything
    type: code-example

``` yaml
apiVersion: core.eda.nokia.com/v1
kind: ClusterRole
metadata:
  name: read-only
  namespace: eda-system
spec:
  coreAccessItems:
    - '*/read'
    - gnoi/file/get
    - gnoi/file/stat
    - ai/chat
    - edash/connect
  resourceRules:
    - apiGroups:
        - '*'
      permissions: read
      resources:
        - '*'
  tableRules:
    - path: .**
      permissions: read
  urlRules:
    - path: /**
      permissions: read
    - path: /core/topology/**
      permissions: readWrite
```

///

/// details | Example `ClusterRole` - Read and write fabric resources and read-only related resources
    type: code-example

``` yaml
apiVersion: core.eda.nokia.com/v1
kind: ClusterRole
metadata:
  name: fabric
  namespace: eda-system
  labels: null
spec:
  description: Read and Write for Fabrics and read-only for related resources
  resourceRules:
    - apiGroups:
      - fabrics.eda.nokia.com
      permissions: readWrite
      resources:
        - '*'
    - apiGroups:
        - routing.eda.nokia.com
        - protocols.eda.nokia.com
        - core.eda.nokia.com
      permissions: read
      resources:
        - '*'
```

///

/// details | Example `ClusterRole` - Read all EDB tables and act on alarms (ack/delete/suppress/etc)
    type: code-example

``` yaml
apiVersion: core.eda.nokia.com/v1
kind: ClusterRole
metadata:
  name: queryandalarms
  labels: null
  namespace: eda-system
spec:
  coreAccessItems:
    - 'alarm/*'
  description: 'Permission to run queries and update alarms (ack/delete/suppress/etc)'
  tableRules:
    - path: .**
      permissions: read
```

///

/// details | Example - Topologies access in specific namespace
    type: code-example

Topology diagrams and their overlays are defined cluster-wide in Nokia EDA, but the state data which populates the topology diagrams is namespaced. Therefore, to limit topologies access to specific namespaces requires a combination of Cluster roles and Roles.

/// details | ClusterRole - Physical topology
    type: code-example

``` yaml
apiVersion: core.eda.nokia.com/v1
kind: ClusterRole
metadata:
  name: topology-definitions
  namespace: eda-system
spec:
  description: Access descriptions of physical topology and its overlays
  resourceRules:
    - apiGroups:
        - topologies.eda.nokia.com/v1alpha1
      permissions: read
      resources:
        - topologygroupings
  urlRules:
    - path: /core/topology/v1
      permissions: read
    - path: /core/topology/v1/topologies.eda.nokia.com_v1_physical
      permissions: read
    - path: /core/topology/v1/topologies.eda.nokia.com_v1_physical/overlay
      permissions: read
    - path: /core/topology/v1/topologies.eda.nokia.com_v1_physical/groupings
      permissions: read
```

///

/// details | Role - Physical topology
    type: code-example

``` yaml
apiVersion: core.eda.nokia.com/v1
kind: Role
metadata:
  name: ns-topo
  namespace: eda
spec:
  description: Access physical topology state in namespace 'eda'
  urlRules:
    - path: /core/topology/v1/topologies.eda.nokia.com_v1_physical/state
      permissions: readWrite
```

///

///

## User management in the Nokia EDA UI

The **Users** page in the UI lists all local and remote Nokia EDA users and provides a summary of user details. You can sort and filter for users using the typical mechanisms.

|Column|Description|
|------|-----------|
|Username|The login name for the user.|
|First name|The first name of the user.|
|Last name|The last name of the user.|
|Enabled|Indicates whether the user account is active or disabled.|
|Last successful login|The timestamp for the user's last successful login.|
|Federated user|The federation provider, if the user is a federation user.|
|Failed logins since successful login|The number of failed log in attempts after a user successfully logs in. This counter resets to 0 after the user successfully logs in again.|
|Last failed login|The timestamp for the user's last login failure.|
|Temporarily disabled|Indicates if a user is temporarily disabled because of exceeding the allowed number of failed log in attempts.|

### Creating a new local user

/// html | div.steps

1. From the **System administration** navigation panel, expand **USER MANAGEMENT** and select **User management**.

2. Select **Users** from the **User management** drop-down list.

3. Click **Create**.

4. In the **User information** section, enter the required information for the new user.

    - a username
    - the user's first and last name
    - the user's email address
  
5. Click **Set password**.

    In the form that opens, provide a password and confirm it. By default, the password is temporary and a user must log in and provide a new password for the newly created account.

6. Assign this user to one or more user groups.

    From the **Assigned user groups** drop-down list, select an existing user group. Optionally, you can create a user without assigning the user to a user group. Later, you can add the user to a user group.

7. Click **Save**.

///

### Managing user accounts

/// admonition | Note
    type: subtle-note
A user with system-administrator privileges cannot delete the built-in admin user or modify its groups or roles.
///

/// html | div.steps

1. From the **System administration** navigation panel, expand **USER MANAGEMENT** and click **User management**.

2. Select **Users** from the **User management** drop-down list.

3. You can act on a single user or many users.

    - To manage a single user, locate the user and click the action that you want to take from the **Table row actions** menu.
        - Click **Edit** to update details for a user such as user first name and last name, and assigned user groups. You can also enable or disable a user.
        - Click **Set password** to set a new password.
    - Alternatively, you can select more than one user, then click the **Table settings &amp; actions button** menu. You can perform one of the following multi-row actions:
        - Delete the selected users.
        - Set passwords for the selected users.
        - Disable or enable the selected users.
4. Click **Save**.

///

### Managing user sessions

To display all user sessions, from the **System administration** navigation panel, expand **USER MANAGEMENT**, and select **User sessions**.

- To filter sessions for a specific user, enter the user name in the filter box.
- To terminate a session for a user, click the **Table row actions** button and select **Logout**.

### Changing your password

Perform this task from any page on the Nokia EDA UI.

/// html | div.steps

1. Click the user icon at the upper right of the screen and select **Change password**.

2. When prompted, log in again with your credentials.

3. Enter your new password and confirm it.

4. Click **Save**.

///

### Enabling OTP from the EDA UI

Use this procedure to enable OTP for all EDA users. When OTP is enabled, users must provide a one-time code when they sign in through the browser. For related information, see [Password policies](#password-policies).

/// html | div.steps

1. From the **System Administration** navigation panel, expand **USER MANAGEMENT**, click **Password Policy**, then click **Edit**.
2. Toggle on the **Enforce OTP** field.
3. Click **Save**.

///

/// admonition | Disabling and then reenabling OTP
    type: subtle-note
If OTP was enabled and then disabled, OTP credentials will no longer be required at login; however, OTP credentials are not removed. If OTP is re-enabled, existing OTP credentials are used at login.
///

### Resetting your own OTP credentials

You can reset the OTP password for your own account at any time.

/// html | div.steps

1. From any page on the Nokia EDA UI, click the user icon at the upper right of the screen and select **Reset OTP credentials**.

2. Click **OK** to confirm.

///

### Resetting the OTP password for another user

Administrators with permission to core access item `aaa/user/resetpassword` can reset OTP passwords for users who cannot reset their own OTP passwords (for example, when a user has lost an authentication device).

/// html | div.steps

1. From the **System Administration** navigation panel, expand **USER MANAGEMENT** and select **Users**.
2. From the **Table row actions** menu, click **Reset OTP credentials**.
3. At the prompt, click **OK** to confirm.

///

### Resetting OTP credentials from Keycloak

If all EDA administrators cannot reset OTP passwords from the EDA UI (for example, a scenario where all admins are unable to use their authentication devices), use this procedure to delete the OTP credentials for an account so the user can create a new one.

/// html | div.steps

1. Log in to the **Keycloak Admin Console** (`https://<domain>:<port>/core/proxy/v1/identity/`) using the internal administrative credentials.
2. Go to the EDA realm, select **Users**, and double click a user.
3. From the **Credentials** tab, click **Delete** from the row action menu.

///

### Viewing user groups

From the **System administration** navigation panel, expand **USER MANAGEMENT**, and click **User management**. Select **User groups** from the drop-down list.

/// admonition | Note
    type: subtle-note
LDAP groups are displayed in the **User groups** page only after they are imported from an LDAP server.
///

### Creating a user group

/// html | div.steps

1. From the **System administration** navigation panel, expand the **USER MANAGEMENT** group, then click **User management**.

2. Select **User groups** from the **User management** drop-down list.

3. Click **Create**.

4. Provide a name for this user group.

5. In the **Assigned users** section, click **+ Add**.

    Select the users that you want to assign to this user group, then click **Save**.

6. From the **Assigned roles** drop-down list, select a role to assign to the user group.

    You can only select one role.

7. Click **Save**.

///

### Deleting user groups

/// html | div.steps

1. From the **System administration** navigation panel, expand the **USER MANAGEMENT** group, then click **User management**.

2. Select **User groups** from the **User management** drop-down list.

3. Delete one or more user groups.

    - To delete one user group, locate the user group that you want to delete and click **Delete** from the **Table row actions** menu.
    - Alternatively, you can click one or more user groups. Then, click **Delete** from the **Table settings &amp; actions** menu.

4. Click **Save**.

///

### Configuring a federation <span id="configure-federation"></span>

/// html | div.steps

1. From the **System administration** navigation panel, expand **USER MANAGEMENT** and select **User management**.

2. Select **Federations** from the **User management** drop-down list.

3. Click **Create**.

4. Configure settings for this federation instance.

    - a unique name
    - the LDAP provider Vendor
    - **Enabled**
    - **Import Users**: By default, this field is set to True; this field is read-only.

5. Configure LDAP server settings.

    Set the following parameters:

    - **Connection URL**
    - **Use TLS**: If this field is set to True, the certificate should be established on the LDAP server side. Ensure the LDAP server's CA is included in the [external trust bundle](./certificate-management.md/#adding-certificates-to-the-bundle).
    - **Bind Type**
    - **User DN**
    - **Username LDAP Attribute**
    - **Timeout**

        Click **Test connection** to test the connection to the LDAP server.

    - **RDN LDAP Attribute**
    - **ID Attribute**
    - **User Object Classes**
    - **User Search Filter**
    - **Search Scope**
    - **Pagination**
    - **Periodic Sync**
    - **Read Only**
  
6. Enable and configure support for bind credentials.

    Set the following parameters:

    - **Bind Credential**
    - **Bind DN**
  
    Click **Test authentication** to verify that the credentials are valid.

7. Enable and configure group federation support.

    If group support is disabled, groups are not synchronized with Nokia EDA. If group support is enabled, set the following parameters:

    - **Object Classes**
    - **Group LDAP DN**
    - **Name LDAP Attribute**
    - **Member Attribute**
    - **Membership Attribute Type**
    - **Membership User Attribute**
    - **Filter**
    - **Retrieval Strategy**
    - **Member Of Attribute**

8. Click **Save**.

///

### Deleting a federation <span id="delete-federation"></span>

/// html | div.steps

1. From the **System administration** navigation panel, expand **USER MANAGEMENT** and click **User management**.

2. Select **Federations** from the **User management** drop-down list.

3. You can delete one federation or multiple federations at a time.

    - Locate the federation that you want to delete and click **Delete** from the **Table row actions** menu.
    - Alternatively, you can select more than one federation, then, click the **Table settings &amp; actions** menu on the upper right of the page and select **Delete**. Click **Save**.

4. Click **Save**.
///

### Modifying the password policy

/// html | div.steps

1. From the **System administration** navigation panel, expand **USER MANAGEMENT**, click **Password policy**, then click **Edit**.

    You can restore the default settings at this point or modify the password properties and lockout policy settings.

2. Modify any of the following password properties:

    - the minimum length of a password
    - the minimum number of lowercase characters
    - the minimum number of symbols or special characters
    - the number of passwords to keep and validate against
    - the minimum number of uppercase characters
    - the minimum number of numerical characters
    - whether the username can be used as a password
    - the duration, in days, for a password to remain valid
    - the hashing algorithm: **ARGON2** (the default), **PBKDF2-SHA512**, **PBKDF2-SHA256**, or **PBKDF2**

3. Modify any of the lockout policy settings:

    - the maximum consecutive failed login attempts before account lockout
    - duration, in seconds, to wait after reaching the maximum login failures before retry is allowed
    - whether to lock the account permanently after maximum number of failed logins
    - duration, in seconds, after which failed login attempts are reset

///

You can also enable two-factor authentication. For instructions, see [Enabling OTP](#enabling-otp-from-the-eda-ui).

### Creating a cluster role <span id="create-cluster-roles"></span>

/// html | div.steps

A `ClusterRole` resource defines a set of permissions to access Nokia EDA resources. Use this procedure to create a cluster role from the Nokia EDA UI.

1. From the **System administration** navigation panel, expand the **USER MANAGEMENT** group, then select **Cluster roles**.

2. If not already selected, click **Resources** from the **Cluster roles** drop-down list.

3. Click **Create**.

4. Provide a name for the `ClusterRole` resource:

5. Provide an optional description for this `ClusterRole` resource.

6. Create the list of resource rules.

    In the Resource Rules section, click **+ Add**.

    1. Under **API Groups**, click **Add item** to create the list of API groups.

    2. Click **None**, **read**, or **readWrite** in the **Permissions** drop-down list.

    3. Under **Resources**, click **+ Add** to specify the resources on which this rule applies.

        You can enter the `*` character, which means match any resource in the matching API groups.

    4. Click **Save**.

7. In the **Table rules** section, click **+ Add**.

    1. Provide the path to the database table to which this rule applies.

    2. Under **Permissions**, from the drop-down list, select **None** or **read**.

    3. Click **Save**.

8. In the URL Rules section, click **+ Add**. Create resource rules for this cluster group.

    1. Provide the path to the API server proxied URL to which this rule applies.

    2. Under **Permissions**, select **None**, **read**, or **readWrite** from the drop-down list.

    3. Click **Save**.

///

### Creating a role <span id="create-roles"></span>

The `Role` resource defines a set of permissions to access Nokia EDA resources. The `Role` resource exists within a namespace.

/// html | div.steps

1. From the **System administration** navigation panel, expand the **USER MANAGEMENT** group, then click **Roles**.

2. If not already selected, click **Resources** from the **Roles** drop-down list.

3. Click **Create**.

4. Provide the following metadata for this resource:

    - name
    - namespace (if none is selected)
  
5. Provide an optional description for this cluster role.

6. In the **Resource rules** section, click **+ Add**. Create resource rules for this cluster group.

    1. Under **API Groups**, click **Add item** to create the list of API groups.

    2. Under **Permissions**, from the drop-down list, select **None**, **Read**, or **ReadWrite**.

    3. Under **Resources**, click **+ Add** to specify the resources on which this rule applies.

        You can enter the `*` character, which means match any resource in the matching API groups.

    4. Click **Add**.

7. In the **Table rules** section, click **+ Add**.

    1. Provide the path to the database table to which this rule applies.

    2. In the **Permissions** drop-down list, select **None** or **Read**.

    3. Click **Save**.

8. In the **URL rules** section, click **+ Add**. Create resource rules for this cluster group.

    1. Provide the path to the API server proxied URL to which this rule applies.

    2. Under **Permissions**, select **None**, **Read**, or **ReadWrite** from the drop-down list.

    3. Click **Save**.

9. Click **Commit** to commit your change immediately or click **Add to transaction** to add this item to transactions to commit later.

///

### Viewing service accounts

From the **System administration** navigation panel, expand **USER MANAGEMENT** and select **User management**. Select **Service accounts** from the **User management** drop-down list.

The **Service accounts** page lists service account clients and the following client settings:

| Parameter | Description |
| --- | --- |
| Client ID | OAuth client identifier. You cannot change the Client ID after you create the service account. |
| Enabled | Whether the service account can authenticate. |
| Name | Display name for the client. |
| Description | Optional description. |
| Roles | Nokia EDA `ClusterRole` and `Role` resources granted to this service account. |

### Creating a service account

/// html | div.steps

1. From the **System administration** navigation panel, expand **USER MANAGEMENT** and select **User management**.
2. Select **Service accounts** from the **User management** drop-down list.
3. Click **Create**.
4. Enter a value for **Client ID**, and optionally provide a name and description.
5. Leave **Enabled** selected if the service account should be able to authenticate immediately.
6. In **Assigned roles**, assign one or more `ClusterRole` or `Role` resources. When you assign a `Role`, select the namespace that contains it.
7. Click **Save**.

///

After you save, the system displays the client secret. Copy the client secret and store it securely. You cannot view the secret again from the list; open the service account to reveal, copy, or regenerate it.

### Managing a service account

/// html | div.steps

1. From the **Service accounts** page, double-click the service account, then click **Edit**.
2. Update the name, description, enabled state, or assigned roles as needed. You cannot change the Client ID.
3. To view the client secret, click the show icon. To copy it, click **Copy**.
4. Click **Save**.

///

### Regenerating a client secret

Regenerating the secret immediately invalidates the previous secret. Applications that still use the old secret cannot authenticate until you update them.

/// html | div.steps

1. From the **Service accounts** page, double-click the service account.
2. Click **Regenerate client secret**.
3. Copy the new secret and update every application that uses this service account.
4. Click **Save**.

///

### Deleting a service account

/// html | div.steps

1. From the **Service accounts** page, delete one or more service accounts.

    - To delete one service account, locate it and click **Delete** from the **Table row actions** menu.
    - Alternatively, select one or more service accounts, then select **Delete** from the **Table settings &amp; actions** menu.

2. Click **Save**.

///

## Privacy considerations

From a privacy perspective, Nokia EDA stores user information securely in a database. This information
includes the username, password, email, first name, last name, and login times of each user in
the system. Additionally, user activity is logged securely for security and support perspectives. The
information is not processed or shared outside of the deployed Nokia EDA environment. A backup contains
the same information for the purpose of restoring the users if a restore is required.
/// Caution
Ensure that you store the backup information securely and limit access to both the running environment and any backup storage environment.

Handle all environments containing privacy-sensitive information according to the regulations that apply
to the location and users of the system and the data.
///

[^1]: Other authentication options are available via the **Keycloak Admin Console**. The EDA UI and API support only managing service accounts using client ID and client secret authentication.