---
resource_name: ConnectPluginHeartbeat
resource_name_plural: connectpluginheartbeats
resource_name_plural_title: Connect Plugin Heartbeats
resource_name_acronym: CH
crd_path: docs/apps/connect.eda.nokia.com/crds/connect.eda.nokia.com_connectpluginheartbeats.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Connect Plugin Heartbeat

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural ) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `ConnectPluginHeartbeat` records plugin liveness. Plugins update it at the interval declared in the
[`ConnectPlugin`](./connectplugin.md) `heartbeatIntervalSeconds` field.

Connect Core uses heartbeats to track plugin liveness. When a plugin misses its heartbeat contract, Connect Core marks
the [`ConnectPlugin`](./connectplugin.md) as stale and raises an alarm. The alarm clears when heartbeats resume.

/// note | System-managed resource

Plugins create `ConnectPluginHeartbeat` objects automatically. Operators do not create or modify them.

///

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
