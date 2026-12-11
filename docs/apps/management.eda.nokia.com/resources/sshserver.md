---
resource_name: SSHServer
resource_name_plural: sshservers
resource_name_plural_title: SSH Servers
resource_name_acronym: SS
crd_path: docs/apps/management.eda.nokia.com/crds/management.eda.nokia.com_sshservers.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# SSH Server

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

The `SSHServer` resource enables a node to function as an SSH server for remote login.

## Algorithms

The algorithms section can be configured to select which ciphers, MAC algorithms, and key-exchange methods the SSH server offers. Each field is an ordered list, where the node will offer the configured algorithms in-order (if supported by the operating system). Leave a field empty to keep the node default for that category. When a list is set, only those entries are enabled, in list order.

For each non-empty list, at least one entry must be supported on the deploy target. Which values apply on each platform is documented in the schema.

## Listening interface

An optional listening interface may be configured to limit which addresses the SSH server binds to. When it is omitted, SSH listens on all addresses in the network instance. EDA resolves addresses from the referenced interface and programs them on the node.

Restricting the SSH server to listen only on a particular IP address does not necessarily protect the node from distributed denial of service (DDoS) attacks. Use a [`ControlPlaneFilter`](-{{ref_app_doc('filters', 'controlplanefilter')}}-) as an alternative.

### Management router

Listening interface cannot be configured when the server uses the [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-). The management IP address of the node will be used as listening address.

### Default router

When the server uses the [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-), the kind may be [`DefaultInterface`](-{{ref_app_doc('routing', 'defaultinterface')}}-) or [`SystemInterface`](-{{ref_app_doc('routing', 'systeminterface')}}-). With system interface and no named interface, EDA resolves the system interface on each node independently.

### Service router

When the server uses a [`Router`](-{{ref_app_doc('services', 'router')}}-), the kind may be [`RoutedInterface`](-{{ref_app_doc('services', 'routedinterface')}}-) or [`IRBInterface`](-{{ref_app_doc('services', 'irbinterface')}}-). The interface must be deployed on the node where the server is deployed.

## OS-specific implementation notes

Some operating systems have specific implementation details that are worth considering.

### SR OS

On SR OS, SSH is enabled by default in the [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-) and the [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-). Listening interface is not supported.

- To disable access on both, create an `SSHServer` that targets the [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-) or the [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-) and set `enabled` to `false`.
- If one should be enabled but not the other, consider using [CPM filters](-{{ref_app_doc('filters', 'controlplanefilter')}}-).

Algorithm settings are node-wide. EDA configures matching server and client algorithm lists. Multiple `SSHServer` resources that disagree on algorithms on the same node are rejected at configure time.

### SR Linux

On SR Linux, SSH is enabled by default in the [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-). If access should be disabled, create an `SSHServer` resource that targets the [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-) and set the `enabled` property to `false`.

/// admonition
    type: warning

On SR Linux, [`Init`](-{{ref_app_doc('bootstrap', 'init')}}-) creates a management SSH server named `mgmt`. To change that default instance, the `SSHServer` resource name must be `mgmt` exactly. Any other name creates a separate SSH server on the node. If that SSH server runs in the same network instance, with the same port number, it will fail to come up.

///

Algorithm lists apply to each SSH server instance. Configuration requires SR Linux 26.10 or newer.

### Cumulus

On Cumulus, most settings apply to the global SSH service, not per logical server instance. Listening interface is not supported.

Router kind selects where SSH listens. Default router leaves SSH in the default routing context across VRFs. Management router binds SSH to the `mgmt` VRF. A service [`Router`](-{{ref_app_doc('services', 'router')}}-) adds that router’s VRF.

Disabling password authentication maps to `pka-only` on the switch. That blocks password login only for users who already have a public key configured. Users without a key can still authenticate with a password.

When the algorithms section is omitted, the switch keeps its defaults. Only part of the cipher, MAC, and key-exchange values exposed in the CRD are valid on Cumulus.

## Dependencies

Each `SSHServer` resource targets either a [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-), a [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-), or a [`Router`](-{{ref_app_doc('services', 'router')}}-). While only one of the three is required, all three are listed as dependencies.

### [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-)

If the `SSHServer` is reachable through a [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-), the resource referenced by the `router` property must exist.

/// note | Management routers cannot be selected through label selectors.
///

### [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-)

If the `SSHServer` is reachable through a [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-), the resource referenced by the `router` property must exist.

Label selectors may be used to select multiple [`DefaultRouters`](-{{ref_app_doc('routing', 'defaultrouter')}}-).

### [`Router`](-{{ref_app_doc('services', 'router')}}-)

If the `SSHServer` is reachable through a [`Router`](-{{ref_app_doc('services', 'router')}}-), the resource referenced by the `router` property must exist.

/// note | Routers cannot be selected through label selectors.
///

## Referenced resources

When a listening interface is configured, see [Listening interface](#listening-interface) for the interface resources that may be referenced.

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
