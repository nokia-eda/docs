# Networks Client Provider Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                                  |
|----------------------|--------------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-        |
| **Supported OS**     | -{{ supported_os_versions() }}-                  |
| **Catalog**          | [Nokia/catalog/networksclientprovider][manifest] |
| **Source Code**      | <small>coming soon</small>                       |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

The Networks Client Provider discovers endpoints that connect to an EDA-managed
fabric. It correlates node MAC, ARP, IPv6 neighbor discovery, and LLDP state
with Services topology. It publishes the result to the `networks` Client Table.

Create a `NetworksClientProviderInstance` to start discovery in one EDA
namespace. The instance creates one operator pod, which updates the
client table when endpoint or topology state changes.

The application requires the
[Services application](-{{ ref_app_doc ('services', 'index.md') }}-). Services
provides the topology resources and state that map node-local interfaces to
EDA [`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-),
[`Router`](-{{ ref_app_doc ('services', 'router') }}-), and
[`Interface`](-{{ ref_app_doc ('interfaces', 'interface') }}-)interface resources.

The application provides the following component:

/// tab | Operators

<div class="grid" markdown>
<div markdown>

* [`Networks Client Provider`](./resources/networksclientproviderinstance.md)

</div>
</div>
///

# Prerequisites

The Networks Client Provider can only collect information when it is available, for this
some configuration needs to be set on the dependent resources.

For bridged discovery, configure the
[`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-) to learn
dynamic proxy-ARP and proxy-ND entries:

```yaml
l2proxyARPND:
  proxyARP: true
  proxyND: true
  dynamicLearning:
    enabled: true
```

For routed discovery through an
[`IRBInterface`](-{{ ref_app_doc ('services', 'irbinterface') }}-), enable its
layer-3 proxy functions:

```yaml
l3ProxyARPND:
  proxyARP: true
  proxyND: true
```

For LLDP discovery through an
[`Interface`](-{{ ref_app_doc ('interfaces', 'interface') }}-), enable LLDP:

```yaml
lldp: true
```