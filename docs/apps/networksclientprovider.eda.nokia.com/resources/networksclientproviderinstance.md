---
resource_name: NetworksClientProviderInstance
resource_name_plural: networksclientproviderinstances
resource_name_plural_title: NCP Instances
resource_name_acronym: NCPI
crd_path: docs/apps/networksclientprovider.eda.nokia.com/crds/networksclientprovider.eda.nokia.com_networksclientproviderinstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Networks Client Provider Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

The Network Client Provider discovers hosts and devices that connect to an
EDA-managed fabric. It correlates node MAC, ARP, IPv6 neighbor discovery, and
LLDP state with Services topology. It writes the resulting endpoint inventory
to the `networks` Client Table.

Each client-table row identifies an endpoint by MAC address, IP address,
[`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-), and
[`Router`](-{{ ref_app_doc ('services', 'router') }}-). The provider data adds
the node, normalized interface, subinterface, VLAN, and interface resource.
LLDP discovery adds the endpoint hostname, client interface, operating system, and
system description.

/// details | Multihoming
type: note

A multi-homed endpoint has one provider
record for each node attachment.

///

The operator does not run until you create a
`NetworksClientProviderInstance`. Each instance monitors one EDA namespace and
creates one operator pod.

/// note | Viewing discovered endpoints

Use the **Discovered Networks Endpoints** dashboard in the EDA UI to view the
client table.

///

## Instance configuration

Set `spec.namespace` to the EDA namespace that contains the fabric and Services
resources. The operator reads state and writes client-table entries only in
this namespace. Only one `NetworksClientProviderInstance` can monitor a given
EDA namespace.

The custom resource and its operator pod can be in any Kubernetes namespace.
The example uses `eda-system`. The resource namespace does not select the EDA
namespace to monitor.

`spec.confidenceLevelOffset` has a default of `0` and a range from `-80` to
`80`. The provider adds the offset to:

- the base confidence of `80` for an IP address borrowed from another provider
  in the `networks` Client Table
- the base confidence of `90` for an LLDP hostname or an interface name that
  comes from an LLDP port description

The provider limits the result to the range `[0, 100]`. Directly observed
endpoint data and unambiguous LLDP data have a confidence of `100`.

Use `spec.resources` to set Kubernetes CPU and memory requests and limits for
the operator container. If a value is absent, the operator uses its default:

| Resource | Request | Limit |
|----------|---------|-------|
| CPU      | `500m`  | `1`   |
| Memory   | `500Mi` | `1Gi` |

## Status

`status.operationalStatus` reports the startup state:

- `Pending`: the provider is starting up, and has not completed the initial discovery.
- `Operational`: the provider completed the startup scan and started endpoint
  discovery.
- `Error`: An error occured, see `status.errorMessage` for the cause.

Runtime collection and write errors are logged. The provider keeps existing
rows for a node when collection for that node fails. A runtime error does not
change `status.operationalStatus`.

## Discovery behavior

For a bridged endpoint, the provider correlates a locally learned MAC address
with active proxy-ARP, proxy-ND, or IRB neighbor state for the same MAC and
`BridgeDomain`. For a directly routed endpoint, it reads dynamic ARP or IPv6
neighbor state and writes a router-only row. A router-only row has an empty
`bridgeDomain` key.

The provider does not publish a learned MAC until it can resolve an IP address.
During a full scan, it can resolve the IP from another fabric node or borrow it
from a row that another client provider published. It does not publish
link-local IPv4 or IPv6 addresses.

Services state maps each node-local attachment to its
[`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-),
[`Router`](-{{ ref_app_doc ('services', 'router') }}-),
[`VLAN`](-{{ ref_app_doc ('services', 'vlan') }}-), and interface resource.
The provider does not publish a row if this topology mapping is absent. It also
filters fabric uplinks.


LLDP enrichment applies only after the provider correlates the neighbor
identity with an existing endpoint row on the same node interface. An
ambiguous LLDP identity is not published.

## Platform restrictions

There are currently no platform restrictions.

## Dependencies


The app requires the Services application.

Endpoint discovery also requires a deployed
[`Fabric`](-{{ ref_app_doc ('fabrics', 'fabric') }}-) in the monitored
namespace. The provider collects leaf and border-leaf nodes from the `Fabric`
status. Services topology can add other attachment nodes, such as breakout
switches.

Deploy the applicable
[`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-),
[`Router`](-{{ ref_app_doc ('services', 'router') }}-),
[`VLAN`](-{{ ref_app_doc ('services', 'vlan') }}-),
[`IRBInterface`](-{{ ref_app_doc ('services', 'irbinterface') }}-), and
[`RoutedInterface`](-{{ ref_app_doc ('services', 'routedinterface') }}-)
resources before you expect endpoint rows.

## Referenced resources

### EDA Namespace

The `namespace` property selects the EDA namespace whose fabric nodes and services topology the provider monitors.

## Examples

/// tab | YAML

```yaml
-{{ include_snippet(resource_name) }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet(resource_name) }}-
EOF
```

///

## Custom Resource Definition

To browse the Custom Resource Definition, go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
