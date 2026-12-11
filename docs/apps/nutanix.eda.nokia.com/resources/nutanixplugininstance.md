---
resource_name: NutanixPluginInstance
resource_name_plural: nutanixplugininstances
resource_name_plural_title: Nutanix Plugin Instances
resource_name_acronym: NP
crd_path: docs/apps/nutanix.eda.nokia.com/crds/nutanix.eda.nokia.com_nutanixplugininstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Nutanix Plugin Instance

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural ) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

A `NutanixPluginInstance` configures and starts the Nutanix Prism Central [Cloud Connect](-{{ ref_app_doc('connect', 'index.md') }}-) plugin. Each instance connects to one Prism Central cluster and registers a [`ConnectPlugin`](-{{ ref_app_doc('connect', 'connectplugin') }}-) with Connect Core.

For installation and operational modes, see the [Nutanix plugin guide](https://docs.eda.dev/user-guide/connect/nutanix/).

## Key fields

- `prismCentralHost` — URL to the Prism Central API, including `https://` scheme and port (typically `9440`).
- `authSecretRef` — name of a Secret in the EDA core namespace with Prism Central credentials (`username`/`password` or `apiKey`).
- `prismCentralTlsVerify` (default `true`) — verify the server certificate. Set to `false` only for lab clusters.
- `prismCentralCertificate` — optional CA certificate string for server verification.
- `prismCentralPollIntervalSeconds` (default `2`) — polling interval in seconds.
- `heartbeatIntervalSeconds` (default `10`) — heartbeat interval sent to Connect Core.
- `pluginNamespace` — EDA namespace where the plugin creates Connect resources.
- `operationalMode` (default `Unrestricted`) — `ConnectManagedOnly`, `EDAManagedOnly`, or `Unrestricted`.

## Dependencies

- [Cloud Connect](-{{ ref_app_doc('connect', 'index.md') }}-) core application.
- A Kubernetes Secret with Prism Central credentials in the EDA core namespace.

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
