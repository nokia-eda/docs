# K8s Client Provider Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                                |
|----------------------|------------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-      |
| **Supported OS**     | -{{ supported_os_versions() }}-                |
| **Catalog**          | [nokia-eda/catalog/k8sclientprovider][manifest]    |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

The K8s Client Provider provides insight about Kubernetes clusters to EDA. It publishes monitored pod and hypervisor
info into the `networks` Client Table. It can correlate data further with data published through the
[`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-) for a
comprehensive end-to-end view.


To run the operator, a [`K8sClientProviderInstance`](./resources/k8sclientproviderinstance.md) has to be created. Each
instance connects to one Kubernetes cluster, monitors a single EDA namespace, and spawns one operator pod. The K8s
Client Provider is separate from the Cloud Connect Kubernetes plugin, which runs on the target cluster instead.


This application requires the [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-)
application, which provides the `networks` Client Table.

The target Kubernetes cluster can optionally run the Cloud Connect Kubernetes plugin. With Cloud Connect, the provider
takes the bridge domain and router of each attachment from Cloud Connect. Without Cloud Connect, it borrows them from
the Networks Client Provider rows that match the pod MAC address, IP address, and VLAN. See
[Client Table records](./resources/k8sclientproviderinstance.md#client-table-records) for the records it writes.

For the Cloud Connect Kubernetes plugin, see the
[Cloud Connect Kubernetes user guide](https://docs.eda.dev/user-guide/connect/kubernetes/).

For deployment steps, see [Usage](./resources/k8sclientproviderinstance.md#usage).

The application provides the following components:

/// tab | Resources
<div class="grid" markdown>
<div markdown>

* [`K8s Client Provider Instance`](./resources/k8sclientproviderinstance.md)

</div>
</div>
///

## Supported versions

The K8s Client Provider supports the same platforms as the Cloud Connect Kubernetes plugin.

## Use with the Networks Client Provider

Enable the Networks Client Provider in the same namespace. Hypervisor records are always written on Networks Client
Provider rows. When the target cluster does not run Cloud Connect, pod records also take the bridge domain, router, and
missing IP addresses from those rows.
