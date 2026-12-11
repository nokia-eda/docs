# VMware vSphere Plugin Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                           |
|----------------------|-------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}- |
| **Supported OS**     | -{{ supported_os_versions() }}-           |
| **Catalog**          | [nokia-eda/catalog/vmware][manifest]      |

[manifest]: https://docs.eda.dev/

The VMware vSphere plugin integrates VMware vCenter distributed vSwitches and port groups with [Cloud Connect](-{{
ref_app_doc ('connect', 'index.md') }}-). It monitors events in vCenter and orchestrates the necessary resources in
EDA. 

This app requires the [Cloud Connect](-{{ ref_app_doc ('connect', 'index.md') }}-) core application.

For architecture, installation, operational modes, and troubleshooting, see
the [VMware vSphere plugin guide](https://docs.eda.dev/user-guide/connect/vmware/vsphere/).

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [VMware Plugin Instances](resources/vmwareplugininstance.md)

</div>
<div markdown>

* [VMware EDA Managed Bridge Domains](resources/vmwareedamanagedbridgedomain.md)

</div>
</div>
///
