---
resource_name: NSXEDAManagedBridgeDomain
resource_name_plural: nsxedamanagedbridgedomains
resource_name_plural_title: NSX EDA Managed Bridge Domains
resource_name_acronym: NM
crd_path: docs/apps/nsx.eda.nokia.com/crds/nsx.eda.nokia.com_nsxedamanagedbridgedomains.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# NSX EDA Managed Bridge Domain

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

An `NSXEDAManagedBridgeDomain` associates an NSX segment with an existing EDA [`BridgeDomain`](-{{ ref_app_doc('services', 'bridgedomain') }}-). Use this resource when the segment-to-bridge-domain mapping is managed from EDA instead of through NSX tags.

The resource supports two segment types: `Overlay` segments (Geneve-backed, identified by transport zone) and `Vlan` segments (identified by segment ID).

For the full EDA-managed workflow, see the [VMware NSX plugin guide](https://docs.eda.dev/user-guide/connect/vmware/nsx/).

## Key fields

- `bridgeDomainName` — the name of the EDA [`BridgeDomain`](-{{ ref_app_doc('services', 'bridgedomain') }}-).
- `pluginName` — the name of the [`ConnectPlugin`](-{{ ref_app_doc('connect', 'connectplugin') }}-) managed by the NSX app.
- `segmentType` — `Overlay` or `Vlan`.
- `overlayTransportZoneID` — the NSX overlay transport zone ID (required when `segmentType` is `Overlay`).
- `vlanSegmentID` — the NSX VLAN segment ID (required when `segmentType` is `Vlan`).

## Dependencies

- An [`NSXPluginInstance`](./nsxplugininstance.md) for the managing plugin.
- An EDA [`BridgeDomain`](-{{ ref_app_doc('services', 'bridgedomain') }}-) in the target namespace.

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
