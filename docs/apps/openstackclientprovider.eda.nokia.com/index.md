# OpenStack Client Provider Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                                      |
|----------------------|------------------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-            |
| **Supported OS**     | -{{ supported_os_versions() }}-                      |
| **Catalog**          | [nokia-eda/catalog/openstackclientprovider][manifest]    |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

The OpenStack Client Provider provides insight about OpenStack deployments to EDA. It publishes monitored VM info into
the `networks` Client Table. It can correlate data further with data published through the
[`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-) for a
comprehensive end-to-end view.

To run the operator, an [`OpenStackClientProviderInstance`](./resources/openstackclientproviderinstance.md) has to be
created. Each instance connects to one OpenStack cloud, monitors a single EDA namespace, and spawns one operator pod.
The OpenStack Client Provider is separate from the Cloud Connect OpenStack plugin, which runs on the target OpenStack
cloud instead.

For the Cloud Connect OpenStack plugin, see the
[Cloud Connect OpenStack user guide](https://docs.eda.dev/user-guide/connect/openstack/).

This application requires the [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-)
application, which provides the `networks` Client Table. See
[Client Table records](./resources/openstackclientproviderinstance.md#client-table-records) for the records it writes.

For deployment steps, see [Usage](./resources/openstackclientproviderinstance.md#usage).

The application provides the following components:

/// tab | Resources
<div class="grid" markdown>
<div markdown>

* [`OpenStack Client Provider Instance`](./resources/openstackclientproviderinstance.md)

</div>
</div>
///

## Supported versions

The OpenStack Client Provider supports the same OpenStack platforms as the Cloud Connect OpenStack plugin.

## Use with the Networks Client Provider

For a complete experience, the Networks Client Provider should also be enabled in the namespace. When the OpenStack
Client Provider cannot determine the bridge domain, IP address, or router of a VM port from Neutron data alone, it
borrows those values from Networks Client Provider rows. See
[Client Table records](./resources/openstackclientproviderinstance.md#client-table-records).
