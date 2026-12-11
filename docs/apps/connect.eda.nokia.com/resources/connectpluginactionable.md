---
resource_name: ConnectPluginActionable
resource_name_plural: connectpluginactionables
resource_name_plural_title: Connect Plugin Actionables
resource_name_acronym: CA
crd_path: docs/apps/connect.eda.nokia.com/crds/connect.eda.nokia.com_connectpluginactionables.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Connect Plugin Actionable

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural ) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `ConnectPluginActionable` represents a work item that Connect Core sends to a plugin (for example `AuditRequested`).
Plugins process actionables based on their `supportedActionables` list.

/// note | System-managed resource

Connect Core creates `ConnectPluginActionable` objects automatically. They are visible through the API for
troubleshooting.

///

## Key fields

- `verb` — the operation keyword (for example `AuditRequested`).
- `attributes` — key-value pairs that provide context for the verb.

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
