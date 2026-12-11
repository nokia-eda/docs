---
resource_name: NSXPluginInstance
resource_name_plural: nsxplugininstances
resource_name_plural_title: NSX Plugin Instances
resource_name_acronym: NP
crd_path: docs/apps/nsx.eda.nokia.com/crds/nsx.eda.nokia.com_nsxplugininstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# NSX Plugin Instance

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural ) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

An `NSXPluginInstance` configures and starts the VMware NSX [Cloud Connect](-{{ ref_app_doc('connect', 'index.md') }}-) plugin. Each instance connects to one NSX Manager and registers a [`ConnectPlugin`](-{{ ref_app_doc('connect', 'connectplugin') }}-) with Connect Core. NSX fabric automation requires matching [VMware vSphere](-{{ ref_app_doc('vmware', 'index.md') }}-) plugins for host and `ConnectInterface` correlation.

For installation and operational modes, see the [VMware NSX plugin guide](https://docs.eda.dev/user-guide/connect/vmware/nsx/).

## Key fields

- `name` — a human-readable description of the plugin.
- `nsxManagementIP` — URL or IP of the NSX Manager.
- `authSecretRef` — name of a Secret in the EDA core namespace with NSX credentials (`username`/`password`).
- `nsxTlsVerify` (default `true`) — verify the NSX Manager certificate. Set to `false` only for lab environments.
- `nsxCertificate` — optional CA certificate string for server verification.
- `nsxPollIntervalSeconds` (default `2`) — polling interval in seconds.
- `externalId` — external identifier for the plugin, used to identify the [`ConnectPlugin`](-{{ ref_app_doc('connect', 'connectplugin') }}-) instance.
- `heartbeatIntervalSeconds` (default `10`) — heartbeat interval sent to Connect Core.
- `pluginNamespace` — EDA namespace where the plugin creates Connect resources.
- `operationalMode` (default `Unrestricted`) — `ConnectManagedOnly`, `EDAManagedOnly`, or `Unrestricted`.
- `vCenters` — list of vCenter associations. Each entry has:
    - `vCenterFQDN` — the FQDN or IP of the vCenter (must match the NSX compute manager).
    - `vmwarePluginName` — the name of the [`VmwarePluginInstance`](-{{ ref_app_doc('vmware', 'vmwareplugininstance') }}-) managing that vCenter.

## Dependencies

- [Cloud Connect](-{{ ref_app_doc('connect', 'index.md') }}-) core application.
- [VMware vSphere](-{{ ref_app_doc('vmware', 'index.md') }}-) plugin app with a configured [`VmwarePluginInstance`](-{{ ref_app_doc('vmware', 'vmwareplugininstance') }}-) for each vCenter.
- A Kubernetes Secret with NSX credentials in the EDA core namespace.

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
