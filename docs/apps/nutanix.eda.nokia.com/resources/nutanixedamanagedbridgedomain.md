---
resource_name: NutanixEDAManagedBridgeDomain
resource_name_plural: nutanixedamanagedbridgedomains
resource_name_plural_title: Nutanix EDA Managed Bridge Domains
resource_name_acronym: NE
crd_path: docs/apps/nutanix.eda.nokia.com/crds/nutanix.eda.nokia.com_nutanixedamanagedbridgedomains.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Nutanix EDA Managed Bridge Domain

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

A `NutanixEDAManagedBridgeDomain` associates a Nutanix Prism Central subnet with an existing EDA [`BridgeDomain`](-{{ ref_app_doc('services', 'bridgedomain') }}-). Use this resource when the subnet-to-bridge-domain mapping is managed from EDA instead of through Prism Central categories.

For the full EDA-managed workflow, see the [Nutanix plugin guide](https://docs.eda.dev/user-guide/connect/nutanix/#using-the-nutanixedamanagedbridgedomain-custom-resource).

## Key fields

- `bridgeDomainName` — the name of the EDA [`BridgeDomain`](-{{ ref_app_doc('services', 'bridgedomain') }}-).
- `pluginName` — the name of the [`ConnectPlugin`](-{{ ref_app_doc('connect', 'connectplugin') }}-) managed by the Nutanix app.
- `subnetId` — the Prism Central subnet UUID.
- `managementType` — `EDA Managed` or `EDA Ignored`.

## Dependencies

- A [`NutanixPluginInstance`](./nutanixplugininstance.md) for the managing plugin.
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
