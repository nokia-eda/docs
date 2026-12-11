---
resource_name: VmwareEDAManagedBridgeDomain
resource_name_plural: vmwareedamanagedbridgedomains
resource_name_plural_title: Vmware EDA Managed Bridge Domains
resource_name_acronym: VE
crd_path: docs/apps/vmware.eda.nokia.com/crds/vmware.eda.nokia.com_vmwareedamanagedbridgedomains.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Vmware EDA Managed Bridge Domain

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural ) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `VmwareEDAManagedBridgeDomain` associates a vCenter distributed port group with an existing EDA [`BridgeDomain`](-{{
ref_app_doc ('services', 'bridgedomain') }}-). Use this resource when the port-group-to-bridge-domain mapping is managed
from EDA instead of through vCenter custom attributes.

For the full EDA-managed workflow, see
the [VMware vSphere plugin guide](https://docs.eda.dev/user-guide/connect/vmware/vsphere/#using-the-vmwareedamanagedbridgedomain-custom-resource).

## Key fields

- `bridgeDomainName` — the name of the EDA [`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-).
- `pluginName` — the name of the [`ConnectPlugin`](-{{ ref_app_doc ('connect', 'connectplugin') }}-) managed by the
  VMware app.
- `dvsName` — the vCenter distributed virtual switch name.
- `dvpName` — the distributed port group name on the vSwitch.
- `datacenterName` — optional name of the vCenter datacenter in which the vSwitch exists.

## Dependencies

- A [`VmwarePluginInstance`](./vmwareplugininstance.md) for the managing plugin.
- An EDA [`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-) in the target namespace.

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

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
