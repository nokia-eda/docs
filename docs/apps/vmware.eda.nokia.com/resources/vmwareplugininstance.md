---
resource_name: VmwarePluginInstance
resource_name_plural: vmwareplugininstances
resource_name_plural_title: Vmware Plugin Instances
resource_name_acronym: VP
crd_path: docs/apps/vmware.eda.nokia.com/crds/vmware.eda.nokia.com_vmwareplugininstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Vmware Plugin Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural ) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `VmwarePluginInstance` configures and starts the VMware vSphere [Cloud Connect](-{{ ref_app_doc ('connect',
'index.md') }}-) plugin. Each instance connects to one vCenter Server Appliance and registers a [`ConnectPlugin`](-{{
ref_app_doc ('connect', 'connectplugin') }}-) with Connect Core.

For installation and operational modes, see
the [VMware vSphere plugin guide](https://docs.eda.dev/user-guide/connect/vmware/vsphere/).

## Key fields

- `vcsaHost` — URL to the vCenter Server Appliance, including `https://` scheme and optional port.
- `authSecretRef` — name of a Secret in the EDA core namespace with vCenter credentials (`username`/`password`).
- `vcsaTlsVerify` (default `true`) — verify the vCenter server certificate. Set to `false` only for lab
  environments.
- `vcsaCertificate` — optional CA certificate string for server verification.
- `externalId` — external identifier for the plugin, used to identify the [`ConnectPlugin`](-{{ ref_app_doc (
  'connect', 'connectplugin') }}-) instance.
- `heartbeatIntervalSeconds` (default `10`) — heartbeat interval sent to Connect Core.
- `pluginNamespace` — EDA namespace where the plugin creates Connect resources.
- `operationalMode` (default `Unrestricted`) — `ConnectManagedOnly`, `EDAManagedOnly`, or `Unrestricted`.

## Dependencies

- [Cloud Connect](-{{ ref_app_doc ('connect', 'index.md') }}-) core application.
- A Kubernetes Secret with vCenter credentials in the EDA core namespace.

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
