---
resource_name: ConnectPlugin
resource_name_plural: connectplugins
resource_name_plural_title: Connect Plugins
resource_name_acronym: CP
crd_path: docs/apps/connect.eda.nokia.com/crds/connect.eda.nokia.com_connectplugins.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Connect Plugin

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural ) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `ConnectPlugin` is the registration record for a Cloud Connect plugin. Plugin apps create or update this object
automatically when they start with valid credentials.

For details on plugin registration and health monitoring, see
the [Cloud Connect user guide](https://docs.eda.dev/user-guide/connect/#plugins).

/// note | System-managed resource

Plugin apps create `ConnectPlugin` objects automatically. Operators use them to verify registration and monitor health.

///

## Key fields

- `pluginType` — identifies the cloud platform (for example `VMware` or `Nutanix`).
- `heartbeatIntervalSeconds` — how often the plugin sends heartbeats. Set to `0` to disable heartbeating.
- `supportedActionables` — action verbs the plugin can handle (for example `AuditRequested`).
- `status.stale` — `true` when heartbeats have stopped. Connect Core raises an alarm.

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
