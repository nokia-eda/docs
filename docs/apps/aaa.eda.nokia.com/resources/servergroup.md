---
resource_name: ServerGroup
resource_name_plural: servergroups
resource_name_plural_title: Server Groups
resource_name_acronym: SG
crd_path: docs/apps/aaa.eda.nokia.com/crds/aaa.eda.nokia.com_servergroups.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Server Group

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

A `ServerGroup` defines a list of AAA (authentication, authorization, and accounting) servers used for remote authentication and accounting and includes settings for RADIUS and TACACS+ servers. Each `ServerGroup` is limited to servers of a single type: either RADIUS or TACACS+.

/// admonition | Server type
    type: info

The **type** field determines the protocol used by all servers in the group (`RADIUS` or `TACACS`). Type-specific options are configured under `radius` (e.g. authentication port, accounting port, retransmit attempts) or `tacacs` (e.g. port, privilege-level authorization).
///

The `routerKind` field specifies which router is used to reach the AAA servers (`DefaultRouter`, `ManagementRouter`, or `Router`). The node waits for a response from an AAA server according to `timeoutSeconds` before retrying or continuing to the next server in the group.

/// admonition
    type: warning

When switching the router through which the remote authentication server is reached via the `ServerGroup`, ensure that the server is actually reachable through that router. It is possible to (temporarily) sever the connection between EDA and the node if the user that EDA uses to authenticate to the node cannot be authenticated through the remote authentication server.

///

## Source interface

The `sourceInterfaceKind` and `sourceInterface` fields pin the source address the node uses when sending RADIUS or TACACS+ traffic to servers in this group. When both are omitted, the node keeps its default source selection. When they are set, `sourceInterfaceKind` selects which interface resource type `sourceInterface` names, subject to the `routerKind` constraints below.

EDA resolves addresses from the referenced interface (or from each node's system interface when the kind is [`SystemInterface`](-{{ref_app_doc('routing', 'systeminterface')}}-) and no interface name is set) and programs the chosen address on each server entry on deploy targets. When several IP addresses qualify, selection uses the following priorities:

- addresses on the node before addresses shared across nodes (for example anycast on an IRB)
- IPv4 or IPv6 to match the remote server when its address is a literal IPv4 or IPv6; otherwise IPv4, then IPv6 only if the interface has no IPv4 in either pool
- within the chosen family on the node, `primary` addresses before non-primary addresses
- among remaining addresses in that family, the numerically lowest on the node, then the numerically lowest shared address

### Management router

`sourceInterfaceKind` and `sourceInterface` are not used when `routerKind` is [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-).

### Default router

When `routerKind` is [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-), the kind may be [`DefaultInterface`](-{{ref_app_doc('routing', 'defaultinterface')}}-) or [`SystemInterface`](-{{ref_app_doc('routing', 'systeminterface')}}-). A named default interface applies on the node where that interface is deployed. With [`SystemInterface`](-{{ref_app_doc('routing', 'systeminterface')}}-) and no interface name, EDA resolves the system interface independently on each node.

### Service router

When `routerKind` is [`Router`](-{{ref_app_doc('services', 'router')}}-), the kind may be [`RoutedInterface`](-{{ref_app_doc('services', 'routedinterface')}}-) or [`IRBInterface`](-{{ref_app_doc('services', 'irbinterface')}}-). The referenced interface must be deployed on the node where this server group applies.

## Deployment

Each node can use multiple methods for the authentication of users. Some common scenarios are:

- Attempt to authenticate using a local user first. If no local user is found, try authentication using RADIUS
- Local authentication is used only when the TACACS+ authentication servers are unresponsive

A `ServerGroup` is deployed onto nodes where it is used for authentication. Those nodes are determined by [`AuthenticationPolicy`](authenticationpolicy.md) resources via its `nodeSelectors` or `nodes` property: any [`AuthenticationPolicy`](authenticationpolicy.md) that lists a `ServerGroup` by name in `authenticationOrder.serverGroupOrder` will ensure the `ServerGroup` is configured on those nodes. 

The `ServerGroup` also specifies which [`NodeGroup`](nodegroup.md) resources must be deployed on the same set of nodes, using `nodeGroupSelectors` or `nodeGroups` (an explicit list of [`NodeGroup`](nodegroup.md) names).

```mermaid
flowchart LR
    AuthenticationPolicy -->|Selects| ServerGroup
    AuthenticationPolicy -->|Selects| TopoNodes
    ServerGroup -->|Selects| NodeGroup
    NodeGroup -->|Deployed on| TopoNodes
```

## Referenced resources

With a configured source interface, see [Source interface](#source-interface) for which interface resources may be referenced.

### [`NodeGroup`](nodegroup.md)

Part of the authentication process is assigning a role to a user. This role determines which services the user can use (SSH, gNMI, ...) and which resources the user can read / modify. These authorization rules are determined by a [`NodeGroup`](nodegroup.md).

The `ServerGroup` allows the selection of [`NodeGroup`](nodegroup.md) resources through the `nodeGroups` or `nodeGroupSelectors` property, to ensure that those authorization rules are present on the node even if they are not used by a locally configured `NodeUser`.

## TACACS+ VSA service requests

On TACACS+ server groups, VSA service requests control which vendor-specific attributes the node asks the server to return during authorization. That lets a remote server drive per-command CLI rules, NETCONF or gRPC access, YANG path access, which services a user may use, or (on SR OS) which local profile maps to a [`NodeGroup`](nodegroup.md). RADIUS has no equivalent.

## TACACS+ privilege-level authorization

Instead of VSAs, the TACACS+ server can return a numeric privilege level for the user. The node maps that level to authorization defined on the switch: each level is a [`NodeGroup`](nodegroup.md) whose `tacacs` privilege level matches.

Privilege-level authorization is a setting on the TACACS+ server group. The `nodeGroups` and `nodeGroupSelectors` fields attach every `NodeGroup` that represents a level the server may return so those groups deploy on the same nodes. Which nodes receive this server group still depends on [`AuthenticationPolicy`](authenticationpolicy.md) selection.

/// admonition | TACACS+ server side
    type: note

How a server assigns privilege levels is outside the scope of EDA. Syntax and attribute names depend on the TACACS+ product. The following fragment is an example for `tac_plus` user definitions included from `tac_user.cfg`.
///

During shell authorization, the server returns a privilege level for the user. Each value corresponds to a [`NodeGroup`](nodegroup.md) whose `tacacs` privilege level matches.

```
user = user0 {
    password = clear "my-supersecure-password-123!"
    default service = permit
    service = shell {
        set priv-lvl = 0
    }
}

user = user5 {
    password = clear "my-supersecure-password-123!"
    default service = permit
    service = shell {
        set priv-lvl = 5
    }
}
```

## OS-specific implementation notes

### SR Linux

Supports command, NETCONF, service, and path authorization requests. gRPC authorization and local profile are not used on SR Linux. Asking for service authorization also allows the TACACS+ server to grant superuser access.

If VSA service requests are omitted, EDA configures the node to request all four. When the section is set, an omitted entry among those four still defaults to requesting that VSA. Setting a request to false opts out.

Privilege-level authorization and VSA service requests are separate modes on SR Linux and cannot be combined.

When privilege-level authorization is enabled, the node maps each TACACS level to the matching authorization role. A user at privilege level 5 also receives the rules configured for levels 0 through 4.

### SR OS

Supports command, NETCONF, gRPC authorization, and local profile requests. Service and path authorization are not used on SR OS.

When VSA service requests are omitted, EDA asks the server for command authorization and local profile by default. gRPC and NETCONF requests are added only when they are explicitly set to true.

When privilege-level authorization is enabled, the node maps each TACACS level to a local profile named after the [`NodeGroup`](nodegroup.md). Only that profile's rules apply, lower levels are treated as completely separate profiles.

## Examples

/// tab | YAML

```yaml
-{{ include_snippet(resource_name) }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet(resource_name) }}-
EOF
```

///

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
