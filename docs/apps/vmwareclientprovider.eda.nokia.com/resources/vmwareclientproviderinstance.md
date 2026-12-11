---
resource_name: VmwareClientProviderInstance
resource_name_plural: vmwareclientproviderinstances
resource_name_plural_title: Vmware Client Provider Instances
resource_name_acronym: VC
crd_path: docs/apps/vmwareclientprovider.eda.nokia.com/crds/vmwareclientprovider.eda.nokia.com_vmwareclientproviderinstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# VMware Client Provider Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `VmwareClientProviderInstance` runs an operator that continuously inventories virtual machines (VMs) and ESXi
hypervisor interfaces in a VMware vCenter. The operator follows vCenter events to keep an in-memory topology of the
distributed virtual switches, correlates each VM NIC with EDA services topology, and publishes Client Table records. The
records show which VMware workload sits behind a MAC and IP address on the fabric.

Each workload record includes the VM MAC and IP address, the
[`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-) through which the NIC is reachable, the VM name and
guest hostname, the guest operating system, the distributed virtual switch (DVS) and port group, the ESXi host and its
uplink interfaces, and the datacenter name. A VM with more than one NIC or IP address appears as multiple records, one
per NIC and IP address.

The operator is opt-in: it does not run until a `VmwareClientProviderInstance` CR is created. Create the CR in the EDA
core namespace (`eda-system`). Each instance connects to one vCenter, monitors a single fabric namespace, and spawns one
operator pod. Discovered endpoints are written to the `networks` Client Table in that namespace.

/// note | Viewing discovered endpoints

Use the **Discovered Networks Endpoints** dashboard in the EDA UI to browse the client table populated by the VMware
Client Provider and the [`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider',
'networksclientproviderinstance') }}-).

///

## Usage

### Prerequisites

Before you deploy the VMware Client Provider, ensure that:

* vCenter is reachable from the EDA cluster over HTTPS.
* You have a vCenter user that can read the inventory: datacenters, distributed virtual switches and port groups,
  hosts, and VMs. The operator only reads from vCenter.
* The [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-) application is installed.

To resolve bridge domains for Connect-managed or EDA-managed port groups, install the
[VMware vSphere plugin](-{{ ref_app_doc ('vmware', 'index.md') }}-). Without it, the provider resolves bridge domains
only through a Networks Client Provider borrow. See [Bridge domain resolution](#bridge-domain-resolution).

### Create the credential Secret

Create a `Secret` in the `eda-system` namespace with `username` and `password` keys.

/// tab | YAML

```yaml
-{{ include_snippet("vmwareclientprovider-secret") }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet("vmwareclientprovider-secret") }}-
EOF
```

///

/// warning | Mandatory label
Secrets used by EDA must have the `eda.nokia.com/backup: "true"` label.
///

### Create the instance

Create the `VmwareClientProviderInstance` in the EDA UI under **System Administration > Client providers > Vmware client
provider instances**, or apply the resource from [Examples](#examples) with the Kubernetes API. Replace the example
values with values for your deployment.

Create the instance and its Secret in `eda-system`. Set `spec.namespace` to the EDA namespace that holds the fabric
where the VMware workloads are attached. Keep `spec.remoteConnectionDetails.vcsaTlsVerify` set to `true` for production
vCenters.

### Verify the installation

Verify that the operator pod is running:

```bash
kubectl get pods -n eda-system | grep vmware-client-provider
```

Check the instance status:

```bash
kubectl get vmwareclientproviderinstances -n eda-system \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.operationalStatus,ERROR:.status.errorMessage
```

For the meaning of each status value, see [Operational status](#operational-status).

Then check the `.namespace.clienttables.v1.networks.v1` client table, or the **Discovered Networks Endpoints** dashboard
in the EDA UI, for `provider-vmware-workload` and `provider-vmware-hypervisor` entries.

## Instance configuration

Each `VmwareClientProviderInstance` declares which fabric namespace the operator publishes inventory into through
`spec.namespace`. Create one instance per vCenter.

`spec.remoteConnectionDetails.vcsaHost` is the host name or IP address of the VCSA, without a scheme.

`spec.remoteConnectionDetails.authSecretRef` is the name of a Secret in the EDA core namespace (`eda-system`). The Secret
must contain the `username` and `password` keys. The instance shows the status `Error` when the Secret or one of the
keys is missing.

`spec.remoteConnectionDetails.vcsaTlsVerify` (default `true`) verifies the vCenter server certificate. Set it to `false`
only for lab environments.

`spec.confidenceLevelOffset` adjusts the confidence of records that contain borrowed values. The property is required.
Set it to `0` to keep the base confidence of 80. See [Confidence levels](#confidence-levels).

The operator reads the vCenter inventory once at startup and then follows vCenter events. It republishes the topology
every 5 seconds and writes to the Client Table only when the records changed.

## Client Table records

The provider writes two entries on rows of the `networks` Client Table, keyed by MAC, IP, bridge domain, and router:

- `provider-vmware-workload`: One record per VM NIC and IP address.
- `provider-vmware-hypervisor`: One record per ESXi physical NIC (pNIC) of a host on a distributed virtual switch.

### Bridge domain resolution

The provider resolves the bridge domain of a port group in this order:

1. A `VmwareEDAManagedBridgeDomain` resource whose `dvsName` and `dvpName` match the port group. See
   [`VmwareEDAManagedBridgeDomain`](-{{ ref_app_doc ('vmware', 'vmwareedamanagedbridgedomain') }}-).
2. A `BridgeDomain` with the name set in the `EdaBridgeDomain` custom attribute of the port group.
3. A `BridgeDomain` with the label `connect.eda.nokia.com/external-id` set to `<dvs>-<vlan>`. The provider tries the
   DVS name first and then the vCenter switch ID (for example `dvs-15572-100`).

When the port group has an `EdaBridgeDomain` attribute that matches no `BridgeDomain`, the provider does not try the
external ID. Trunk port groups and NSX-backed port groups have no bridge domain.

When none of these match, the provider borrows the bridge domain from the `networks` row that has the same MAC address,
IP address, and VLAN. When no row matches, the record has no bridge domain and is not published. When rows with different
bridge domains match, the operator omits the record and logs it.

### Borrowed IP address and router

The provider also borrows values from rows that the Networks Client Provider published in the same namespace:

- A missing IP address comes from the row with the same MAC address and bridge domain. When several rows match, the
  provider uses the lowest IP address.
- The router comes from the row with the same MAC address, bridge domain, and IP address. When the rows disagree, the
  record is not published.

### Confidence levels

Records built from vCenter and EDA data alone have confidence 100 for each populated field. When the provider borrows the
bridge domain, IP address, or router from another row, every field of the record has the borrowed confidence: 80 plus
`confidenceLevelOffset`. The operator clamps the result to `[0, 100]`.

## Operational status

The `status.operationalStatus` field reports the health of the operator instance:

- `Pending`: the operator is starting and has not yet published the initial inventory.
- `Operational`: the initial inventory was published and no error is active.
- `Error`: the instance configuration, the connection to vCenter, or a Client Table write failed. `status.errorMessage`
  gives the cause.

The status is `Error` immediately when `namespace`, `vcsaHost`, or `authSecretRef` is empty, when the Secret does not
exist, or when the Secret has no `username` or `password`. When the connection to vCenter stops, the operator reports the
error and reconnects with a backoff from 5 seconds to 5 minutes. A failed Client Table write is retried on the next 
refresh, and the status returns to `Operational` after a successful write.

## Dependencies

This application requires the [Networks Client Provider](-{{ ref_app_doc ('networksclientprovider', 'index.md') }}-)
application for the `networks` Client Table. Borrowed values depend on rows that the
[`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-) publishes
in the same namespace.

The [VMware vSphere plugin](-{{ ref_app_doc ('vmware', 'index.md') }}-) is optional. It provides the
`VmwareEDAManagedBridgeDomain` resources and the Connect-managed `BridgeDomain` resources used for
[bridge domain resolution](#bridge-domain-resolution).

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
