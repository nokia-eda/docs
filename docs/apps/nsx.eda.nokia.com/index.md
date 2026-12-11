# VMware NSX Plugin Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                           |
|----------------------|-------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}- |
| **Supported OS**     | -{{ supported_os_versions() }}-           |
| **Catalog**          | [nokia-eda/catalog/nsx][manifest]         |

[manifest]: https://docs.eda.dev/

The VMware NSX plugin integrates NSX segments and transport configuration with [Cloud Connect](-{{ ref_app_doc (
'connect', 'index.md') }}-). It manages both VLAN and overlay segments and depends on matching [VMware vSphere](-{{
ref_app_doc ('vmware', 'index.md') }}-) plugins for host and interface correlation.

This app requires the [Cloud Connect](-{{ ref_app_doc ('connect', 'index.md') }}-) core application and
the [VMware vSphere](-{{ ref_app_doc ('vmware', 'index.md') }}-) plugin app.

For architecture, installation, operational modes, and troubleshooting, see
the [VMware NSX plugin guide](https://docs.eda.dev/user-guide/connect/vmware/nsx/).

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [NSX Plugin Instances](resources/nsxplugininstance.md)

</div>
<div markdown>

* [NSX EDA Managed Bridge Domains](resources/nsxedamanagedbridgedomain.md)

</div>
</div>
///
