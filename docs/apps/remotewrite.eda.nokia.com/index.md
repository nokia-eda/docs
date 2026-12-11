# Remote-write Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/remote-write ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

This application exports metrics to Remote Server adhering to Prometheus Remote-Write Specifications v1.0.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`ClusterDestination`](resources/clusterdestination.md)
* [`ClusterExport`](resources/clusterexport.md)
* [`Destination`](resources/destination.md)
* [`Export`](resources/export.md)

</div>
</div>
///
