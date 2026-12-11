---
resource_name: NutanixClientProviderInstance
resource_name_plural: nutanixclientproviderinstances
resource_name_plural_title: Nutanix Client Provider Instances
resource_name_acronym: NC
crd_path: docs/apps/nutanixclientprovider.eda.nokia.com/crds/nutanixclientprovider.eda.nokia.com_nutanixclientproviderinstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Nutanix Client Provider Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `NutanixClientProviderInstance` runs an operator that continuously inventories virtual machines (VMs) and AHV
hypervisor interfaces in a Nutanix Prism Central cluster. The operator correlates each VM NIC with EDA services
topology and publishes Client Table records, so operators can see which Nutanix workload sits behind a MAC and IP
address on the fabric.

Each workload record includes the VM MAC and IPv4 address, the
[`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-) through which the NIC is reachable, the VM name and
external ID, the subnet and virtual switch, the AHV host and its uplink interfaces, and the cluster name. A VM with more
than one NIC appears as multiple records, one per NIC.

The operator is opt-in: it does not run until a `NutanixClientProviderInstance` CR is created. Create the CR in the EDA
core namespace (`eda-system`). Each instance connects to one Prism Central cluster, monitors a single fabric namespace,
and spawns one operator pod. Discovered endpoints are written to the `networks` Client Table in that namespace.

/// note | Viewing discovered endpoints

Use the **Discovered Networks Endpoints** dashboard in the EDA UI to browse the client table populated by the Nutanix
Client Provider and the [`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider',
'networksclientproviderinstance') }}-).

///

## Usage

### Prerequisites

Before you deploy the Nutanix Client Provider, ensure that:

* Nutanix Prism Central is reachable from the EDA cluster over HTTPS, typically on port `9440`.
* You have a Prism Central user that can read hosts, host NICs, virtual switches, subnets, categories, VMs, and domain
  managers. The operator only reads from Prism Central.
* The [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-) application is installed.

To resolve bridge domains for Connect-managed or EDA-managed Nutanix subnets, install the
[Cloud Connect Nutanix Prism Central plugin](https://docs.eda.dev/user-guide/connect/nutanix/). Without it, the
provider resolves bridge domains only through a Networks Client Provider borrow. See
[Bridge domain resolution](#bridge-domain-resolution).

### Create the credential Secret

Create a `Secret` in the `eda-system` namespace with `username` and `password` keys.

/// tab | YAML

```yaml
-{{ include_snippet("nutanixclientprovider-secret") }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet("nutanixclientprovider-secret") }}-
EOF
```

///

/// warning | Mandatory label
Secrets used by EDA must have the `eda.nokia.com/backup: "true"` label.
///

### Create the instance

Create the `NutanixClientProviderInstance` in the EDA UI under **System Administration > Client providers > Nutanix
client providers**, or apply the resource from [Examples](#examples) with the Kubernetes API. Replace the example
values with values for your deployment.

Create the instance and its Secret in `eda-system`. Set `spec.namespace` to the EDA namespace that holds the fabric
where the Nutanix workloads are attached. Keep `spec.prismCentralTlsVerify` set to `true` for production clusters.

### Verify the installation

Verify that the operator pod is running:

```bash
kubectl get pods -n eda-system -l eda.nokia.com/app=nutanixclientprovider
```

The operator Deployment is named `nutanixclientprovider-<instance-name>`. Check its logs for Prism Central errors:

```bash
kubectl logs -n eda-system deployment/nutanixclientprovider-prism-central-01
```

Then check the `.namespace.clienttables.v1.networks.v1` client table, or the **Discovered Networks Endpoints** dashboard
in the EDA UI, for `provider-nutanix-workload` and `provider-nutanix-hypervisor` entries.

## Instance configuration

Each `NutanixClientProviderInstance` declares which fabric namespace the operator publishes inventory into through
`spec.namespace`. Create one instance per Prism Central cluster.

`spec.prismCentralHost` is the URL of the Prism Central API, including the `http://` or `https://` scheme and an
optional port (typically `9440`). The host must be an IPv4 address, an IPv6 address in brackets, or a fully qualified
domain name with at least two labels. The instance is rejected when the URL does not match these rules.

`spec.authSecretRef` is the name of a Secret in the EDA core namespace (`eda-system`). The Secret must contain the
`username` and `password` or `apiKey` keys.
The operator pod reads both keys at startup and does not start when the Secret or a key
is missing.

`spec.prismCentralTlsVerify` (default `true`) verifies the Prism Central server certificate. Set it to `false` only for
lab clusters. To trust a private CA, set the PEM-encoded CA certificate in `spec.prismCentralCertificate` or add it to
the external trust bundle.

`spec.prismCentralPollIntervalSeconds` (default `2`) sets the interval between full inventory polls of Prism Central,
in seconds. Each poll reads all hosts, host NICs, virtual switches, subnets, and VMs. For large Prism Central
deployments, increase the interval to reduce the load on Prism Central and EDA.

`spec.confidenceLevelOffset` adjusts the confidence of records that contain borrowed values. The property is required
and has no default. Set it to `0` to keep the base confidence of 80. See
[Confidence levels](#confidence-levels).

Changes to the instance roll out a new operator pod. Changes to the Secret do not: restart the operator Deployment after
you update the credentials.

## Client Table records

The provider writes two entries on rows of the `networks` Client Table, keyed by MAC, IP, bridge domain, and router:

- `provider-nutanix-workload`: One record per VM NIC.
- `provider-nutanix-hypervisor`: One record per compute node interface.


### Bridge domain resolution

The provider resolves the bridge domain of a VM NIC from the Prism Central subnet in this order:

1. A `NutanixEDAManagedBridgeDomain` resource whose subnet ID matches the subnet. This resource comes from the
   Cloud Connect Nutanix Prism Central plugin.
2. A `BridgeDomain` with the same name as the subnet, when the subnet has the `connect.eda.nokia.com` category set to
   `EDA Managed` or `EDA Ignored`.
3. A `BridgeDomain` with the label `connect.eda.nokia.com/external-id` set to `<virtual-switch-id>.<vlan-id>`.

When none of these match, the provider borrows the bridge domain and router from the `networks` row that has the same
MAC and IP address and the same VLAN. When no row or more than one row
matches, the NIC is not published.

### Confidence levels

Records built from Prism Central and EDA data alone have confidence 100 for each populated field. When the provider
borrows the bridge domain or router from another row, every field of the record has the borrowed confidence: 80 plus
`confidenceLevelOffset`. The operator clamps the offset to `[-80, 80]` and the result to `[0, 100]`. Empty fields have
confidence 0.

## Operational status

The `status.operationalStatus` field reports the health of the operator instance:

- `Pending`: the operator is starting, or is retrying a failed Client Table write.
- `Operational`: the last poll succeeded and all records were written to the Client Table.
- `Error`: the last OpenStack poll failed, or two consecutive Client Table writes failed. `status.errorMessage` gives
  the cause.

A failed Client Table write is retried with backoff, and the status shows `Pending` during the retries. Records from a
partly failed write stay in place until the next successful poll replaces them.

## Dependencies

This application requires the [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-)
application for the `networks` Client Table. Hypervisor records and borrowed workload values depend on rows that the
[`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-) publishes
in the same namespace.

The Cloud Connect Nutanix Prism Central plugin is optional. It provides the `NutanixEDAManagedBridgeDomain` resources
and the Connect-managed `BridgeDomain` resources used for [bridge domain resolution](#bridge-domain-resolution).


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

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
