# Cloud Connect Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                           |
|----------------------|-------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}- |
| **Supported OS**     | -{{ supported_os_versions() }}-           |
| **Catalog**          | [nokia-eda/catalog/connect][manifest]     |

[manifest]: https://docs.eda.dev/

Cloud Connect bridges the hypervisor and cloud control plane with the EDA fabric so fabric configuration can track
compute and network state. The central axis of Cloud Connect is the [`ConnectInterface`](resources/connectinterface.md)
which allows networking concepts
to be defined based on the compute world, instead of the network fabric. It will then bridge that gap using LLDP to
identify the correct [`Interfaces`](-{{ ref_app_doc ('interfaces', 'interface') }}-) involved in the network.

This application does not provide much functionality on its own, rather it is the central brain for Cloud Connect
Plugins
to orchestrate resources and create [`ConnectInterfaces`](resources/connectinterface.md).

For architecture, installation, integration modes, and troubleshooting, see
the [Cloud Connect user guide](https://docs.eda.dev/user-guide/connect/).

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [Connect Interfaces](resources/connectinterface.md)
* [Connect Audits](resources/connectaudit.md)
* [Connect Plugins](resources/connectplugin.md)

</div>
<div markdown>

* [Connect Plugin Actionables](resources/connectpluginactionable.md)
* [Connect Plugin Heartbeats](resources/connectpluginheartbeat.md)

</div>
</div>
///
