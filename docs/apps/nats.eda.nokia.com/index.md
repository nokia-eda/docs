# Natsexporter Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/natsexporter ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

Publish EDA alarms or any EDB object to a NATS cluster.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`ClusterExport`](resources/clusterexport.md)
* [`ClusterPublisher`](resources/clusterpublisher.md)
* [`Export`](resources/export.md)
* [`Publisher`](resources/publisher.md)

</div>
</div>
///
