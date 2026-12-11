# VMware Client Provider Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                                        |
|----------------------|--------------------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-              |
| **Supported OS**     | -{{ supported_os_versions() }}-                        |
| **Catalog**          | [nokia-eda/catalog/vmwareclientprovider][manifest]     |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

The VMware Client Provider provides insight about VMware vCenter deployments to EDA. It monitors virtual machines (VMs)
and ESXi hypervisor interfaces on vSphere distributed switches, and publishes them into the `networks` Client Table. It
can correlate data further with data published through the
[`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-) for a
comprehensive end-to-end view.

To run the operator, a [`VmwareClientProviderInstance`](./resources/vmwareclientproviderinstance.md) must be created.
Each instance connects to one vCenter Server Appliance (VCSA), monitors a single EDA namespace, and spawns one operator
pod. The VMware Client Provider is separate from the [VMware vSphere plugin](-{{ ref_app_doc ('vmware', 'index.md')
}}-), which manages port groups from EDA. The client provider only reads from vCenter.

For the Cloud Connect VMware vSphere plugin, see the
[VMware vSphere plugin guide](https://docs.eda.dev/user-guide/connect/vmware/vsphere/).

This application requires the [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-)
application, which provides the `networks` Client Table. See
[Client Table records](./resources/vmwareclientproviderinstance.md#client-table-records) for the records it writes.

For deployment steps, see [Usage](./resources/vmwareclientproviderinstance.md#usage).

The application provides the following components:

/// tab | Resources
<div class="grid" markdown>
<div markdown>

* [`VMware Client Provider Instance`](./resources/vmwareclientproviderinstance.md)

</div>
</div>
///

## Supported versions

The VMware Client Provider supports the same vCenter versions as the VMware vSphere plugin.

## Use with the Networks Client Provider

For a complete experience, the Networks Client Provider should also be enabled in the namespace. When the VMware Client
Provider cannot resolve the bridge domain of a VM NIC from vCenter and EDA data, it borrows the bridge domain from the
Networks Client Provider row that matches the NIC MAC address, IP address, and VLAN. It also borrows a missing IP address
and the router from those rows. See
[Client Table records](./resources/vmwareclientproviderinstance.md#client-table-records).
