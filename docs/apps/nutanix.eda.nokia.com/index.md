# Nutanix Prism Central Plugin Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                           |
|----------------------|-------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}- |
| **Supported OS**     | -{{ supported_os_versions() }}-           |
| **Catalog**          | [nokia-eda/catalog/nutanix][manifest]     |

[manifest]: https://docs.eda.dev/

The Nutanix Prism Central plugin integrates Nutanix virtual switches and subnets with [Cloud Connect](-{{ ref_app_doc (
'connect', 'index.md') }}-). It monitors events in Prism Central and orchestrates the necessary resources in
EDA.

This app requires the [Cloud Connect](-{{ ref_app_doc ('connect', 'index.md') }}-) core application.

For architecture, installation, operational modes, and troubleshooting, see
the [Nutanix plugin guide](https://docs.eda.dev/user-guide/connect/nutanix/).

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [Nutanix Plugin Instances](resources/nutanixplugininstance.md)
* [Nutanix EDA Managed Bridge Domains](resources/nutanixedamanagedbridgedomain.md)

</div>
</div>
///
