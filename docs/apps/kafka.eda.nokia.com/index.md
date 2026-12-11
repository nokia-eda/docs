# Kafka-exporter Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/kafkaexporter ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

This application publishes alarms and state information from the network to a kafka cluster.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`ClusterProducer`](resources/clusterproducer.md)
* [`Producer`](resources/producer.md)

</div>
</div>
///
