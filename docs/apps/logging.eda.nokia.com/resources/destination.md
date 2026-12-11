---
resource_name: Destination
resource_name_plural: destinations
resource_name_plural_title: Destinations
resource_name_acronym: D
crd_path: docs/apps/logging.eda.nokia.com/crds/logging.eda.nokia.com_destinations.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Destination

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

A logging `Destination` receives log messages captured by one or more [`Source`](./source.md) resources. The [`Log`](./log.md) resource deploys the `Destination` to a node and determines which `Source` resources are used for it.

The logging app supports three destination types:

- Memory: stored in memory on the node
- File: stored in a file on the node
- Syslog: sent to an external syslog server

## Rotation and retention

Different operating systems accept different parameters for `Destination` resources of type `Memory` and `File`. Some, such as SR Linux, monitor file size, while others, such as SR OS, monitor the number of lines or the log file's time span.

If the `rotation` parameters are not defined, the defaults for that particular operating system are used. If they are defined, then the `Destination` may not be configurable across multiple operating systems.

## Syslog router

For a `Destination` of type `Syslog`, the syslog server can be reached through the out-of-band [ManagementRouter](-{{ref_app_doc('bootstrap', 'managementrouter')}}-), the [DefaultRouter](-{{ref_app_doc('routing', 'defaultrouter')}}-), or a virtual [`Router`](-{{ ref_app_doc('services', 'router' )}}-).

## Syslog source interface

Syslog destinations can optionally pin the source address the node uses when sending messages to the remote server. The source interface kind is set together with a reference to an interface resource. EDA reads listening addresses from that resource and programs an address on each node where the destination is deployed.

EDA applies the following when choosing one address:

- node-specific addresses before shared addresses (for example anycast on an IRB)
- the IP version of the remote syslog server when that address is an IPv4 or IPv6 address, otherwise IPv4 first.
- addresses marked `primary` before non-primary addresses in that candidate set

### Management router

Source interface cannot be configured when traffic uses the [ManagementRouter](-{{ref_app_doc('bootstrap', 'managementrouter')}}-). The source IP address will be set to the management IP address of the node.

### Default router

When syslog traffic uses the [DefaultRouter](-{{ref_app_doc('routing', 'defaultrouter')}}-), the interface kind may be [`DefaultInterface`](-{{ref_app_doc('routing', 'defaultinterface')}}-) or [`SystemInterface`](-{{ref_app_doc('routing', 'systeminterface')}}-). If system interfaces are used as source addresses, no interface reference must be provided: EDA resolves the system interface on each node independently.

### Service router

When router kind is [`Router`](-{{ref_app_doc('services', 'router')}}-), the interface kind may be [`RoutedInterface`](-{{ref_app_doc('services', 'routedinterface')}}-) or [`IRBInterface`](-{{ref_app_doc('services', 'irbinterface')}}-). The referenced interface must be deployed on the node where the destination applies.

## OS-specific implementation notes

### Cumulus

On Cumulus nodes, only syslog is supported as a destination. Memory and file destinations are not supported. Syslog over TLS is not supported. Source interface is not applied in NVUE configuration.

### Arista EOS

On EOS, memory, file, and syslog destinations become switch-wide logging settings rather than separate named targets on the device.

Memory destinations control the in-memory log buffer. File destinations enable the on-flash persistent log. EOS keeps one persistent log at a fixed path, so multiple file destinations on the same node all apply to that log.

## Dependencies

### [`Router`](-{{ref_app_doc('services', 'router')}}-)

If the `routerKind` is set to `Router`, then a valid [`Router`](-{{ref_app_doc('services', 'router')}}-) resource reference must be provided.

## Referenced resources

Memory and file destinations do not reference other EDA resources.

For syslog with a configured source interface, see [Syslog source interface](#syslog-source-interface) for the interface resources that may be referenced.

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

To browse the Custom Resource Definition, go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
