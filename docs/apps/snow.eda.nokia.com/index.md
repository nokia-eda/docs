# Service-now Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/servicenow ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

This application creates ServiceNow incidents based on alarms from the network.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`ClusterIncident`](resources/clusterincident.md)
* [`ClusterInstance`](resources/clusterinstance.md)
* [`CreateIncident`](resources/createincident.md)
* [`Incident`](resources/incident.md)
* [`Instance`](resources/instance.md)

</div>
</div>
///
