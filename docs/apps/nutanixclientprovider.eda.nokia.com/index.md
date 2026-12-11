# Nutanix Client Provider Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                                  |
|----------------------|--------------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-        |
| **Supported OS**     | -{{ supported_os_versions() }}-                  |
| **Catalog**          | [nokia-eda/catalog/nutanixclientprovider][manifest]  |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

The Nutanix Client Provider provides insight about Nutanix Prism Central deployments to EDA. It polls virtual machines,
their NICs, and AHV hypervisor interfaces, and publishes them into the `networks` Client Table. It can correlate data
further with data published through the
[`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-) for a
comprehensive end-to-end view.

To run the operator, a [`NutanixClientProviderInstance`](./resources/nutanixclientproviderinstance.md) must be created.
Each instance connects to one Prism Central cluster, monitors a single EDA namespace, and spawns one operator pod. The
Nutanix Client Provider is separate from the Cloud Connect Nutanix Prism Central plugin, which manages Nutanix subnets
from EDA. The client provider only reads from Prism Central.

For the Cloud Connect Nutanix Prism Central plugin, see the
[Cloud Connect Nutanix user guide](https://docs.eda.dev/user-guide/connect/nutanix/).

This application requires the [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-)
application, which provides the `networks` Client Table. See
[Client Table records](./resources/nutanixclientproviderinstance.md#client-table-records) for the records it writes.

For deployment steps, see [Usage](./resources/nutanixclientproviderinstance.md#usage).

The application provides the following components:

/// tab | Resources
<div class="grid" markdown>
<div markdown>

* [`Nutanix Client Provider Instance`](./resources/nutanixclientproviderinstance.md)

</div>
</div>
///

## Supported versions

The Nutanix Client Provider supports the same Prism Central versions as the Cloud Connect Nutanix Prism Central plugin.

## Use with the Networks Client Provider

For a complete experience, the Networks Client Provider should also be enabled in the namespace. When the Nutanix Client
Provider cannot resolve the bridge domain of a VM NIC from Prism Central and EDA data, it borrows the bridge domain and
router from the Networks Client Provider row that matches the NIC MAC address, IP address, and VLAN. Hypervisor records
are published only for host NICs that the Networks Client Provider learned through LLDP. See
[Client Table records](./resources/nutanixclientproviderinstance.md#client-table-records).
