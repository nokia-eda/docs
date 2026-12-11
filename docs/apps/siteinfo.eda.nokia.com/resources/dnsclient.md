---
resource_name: DNSClient
resource_name_plural: dnsclients
resource_name_plural_title: DNS Clients
resource_name_acronym: DC
crd_path: docs/apps/siteinfo.eda.nokia.com/crds/siteinfo.eda.nokia.com_dnsclients.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# DNS Client

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

The `DNSClient` resource configures the node to use one or more remote DNS servers and an optional domain search list. When resolving FQDNs, the `DNSClient` will use the [network instance](#router-kind) that it is configured in.

Server entries may be IPv4 or IPv6. The search list, when set, may contain at most one domain.

## Router kind

Router kind selects the routing context used for DNS resolution on the node.

- [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-) uses the management network instance.
- [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-) uses the default routing instance on each selected node.
- [`Router`](-{{ref_app_doc('services', 'router')}}-) uses a service router VRF where that router is deployed on the node.

Either named routers or label selectors must be provided.

## OS-specific implementation notes

### SR OS

On SR OS, only router kind [`Router`](-{{ref_app_doc('services', 'router')}}-) is supported. The `DNSClient` does not configure DNS resolution through the [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-) or [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-) on SR OS nodes.

### SR Linux

On SR Linux releases before 26.3, DNS client configuration is limited to a single network-instance context on the node.

### Cumulus

On Cumulus, all three router kinds are supported.

### Arista EOS

On Arista EOS, router kind [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-) and [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-) are supported. Reaching the DNS server through a virtual service [`Router`](-{{ref_app_doc('services', 'router')}}-) is not supported.

When router kind is [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-), each target node must have a resolvable system interface.

## Dependencies

### [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-)

When router kind is [`ManagementRouter`](-{{ref_app_doc('bootstrap', 'managementrouter')}}-), the referenced management router resources must exist.

### [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-)

When router kind is [`DefaultRouter`](-{{ref_app_doc('routing', 'defaultrouter')}}-), the referenced default router resources must exist. Label selectors may be used to select multiple [`DefaultRouters`](-{{ref_app_doc('routing', 'defaultrouter')}}-).

### [`Router`](-{{ref_app_doc('services', 'router')}}-)

When router kind is [`Router`](-{{ref_app_doc('services', 'router')}}-), the referenced [`Router`](-{{ref_app_doc('services', 'router')}}-) resources must exist, and each must be deployed on the nodes where the DNS client applies.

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
