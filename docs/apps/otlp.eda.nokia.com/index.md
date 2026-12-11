# Otlp-exporter Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/otlp-exporter ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

Publish EDA metrics to an OpenTelemetry receiver.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`ClusterMetricExport`](resources/clustermetricexport.md)
* [`ClusterReceiver`](resources/clusterreceiver.md)
* [`MetricExport`](resources/metricexport.md)
* [`Receiver`](resources/receiver.md)

</div>
</div>
///
