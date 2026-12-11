---
resource_name: OpenStackClientProviderInstance
resource_name_plural: openstackclientproviderinstances
resource_name_plural_title: OpenStack Client Provider Instances
resource_name_acronym: OSC
crd_path: docs/apps/openstackclientprovider.eda.nokia.com/crds/openstackclientprovider.eda.nokia.com_openstackclientproviderinstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# OpenStack Client Provider Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

The OpenStack Client Provider is an operator that continuously inventories virtual machines in an OpenStack cloud. It
authenticates to Keystone using a Kubernetes Secret, polls Nova and Neutron on a configurable interval, and correlates
VM ports with EDA services topology to produce Client Table records.

Each record includes the VM MAC and IP address, the [`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-)
through which the port is reachable, the Nova server identity, and the compute node that hosts the VM. Dual-homed VMs
with more than one Neutron port appear as multiple records, one per port and fixed IP.

The operator is opt-in: it does not run until an `OpenStackClientProviderInstance` CR is created. Create the CR in the
EDA core namespace (`eda-system`). Each instance connects to one OpenStack cloud, monitors a single fabric namespace,
and spawns one operator pod. Discovered VM ports are written to the `networks` Client Table in that namespace.

/// note | Viewing discovered endpoints

Use the **Discovered Networks Endpoints** dashboard in the EDA UI to browse the client table populated by the OpenStack
Client Provider and the [`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider',
'networksclientproviderinstance') }}-).

///

## Usage

### Prerequisites

Before you deploy the OpenStack Client Provider Instance, ensure that:

* You have OpenStack credentials that can read Nova servers and Neutron networks, ports, and segments. With the right
  to list servers in all projects (admin role, or the `os_compute_api:servers:index:get_all_tenants` policy), the
  provider inventories every project. Otherwise, it inventories only the project that the token is scoped to.
* The Neutron segments extension is available

To correlate Connect-managed or EDA-managed networks, install the
[Cloud Connect Core](https://docs.eda.dev/user-guide/connect/cloud-connect-installation/) application in EDA and the
[OpenStack plugin](https://docs.eda.dev/user-guide/connect/openstack/installation/) on the target cloud. Without them,
the provider resolves bridge domains only through a matching `VLAN` resource or a Networks Client Provider borrow.

### Create the credential Secret

Create a `Secret` in the `eda-system` namespace. The example uses password authentication. For the supported
authentication methods and keys, see [Instance configuration](#instance-configuration).

/// tab | YAML

```yaml
-{{ include_snippet("openstackclientprovider-secret") }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet("openstackclientprovider-secret") }}-
EOF
```

///

/// warning | Mandatory label
Secrets used by EDA must have the `eda.nokia.com/backup: "true"` label.
///

### Create the instance

Create the `OpenStackClientProviderInstance` in the EDA UI under **System Administration > Client providers > OpenStack
client providers**, or apply the resource from
[Examples](#examples) with the Kubernetes API. Replace the example values with values for your deployment.

Create the instance and its Secret in `eda-system`. Set the instance's `namespace` property to the EDA namespace that
holds the fabric where the OpenStack workloads are attached. Keep `remoteConnectionDetails.tlsVerify` set to `true`
for production clouds.

### Verify the installation

Verify that the operator pod is running:

```bash
kubectl get pods -n eda-system | grep openstack-client-provider
```

Check the instance status:

```bash
kubectl get oscp -n eda-system \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.operationalStatus,ERROR:.status.errorMessage
```

When the last poll failed, `status.errorMessage` and the `Ready` condition show whether the call to Keystone, Nova, or
Neutron failed. For the meaning of each status value, see [Operational status](#operational-status).

Then check the `.namespace.clienttables.v1.networks.v1` client table, or the **Discovered Networks Endpoints** dashboard
in the EDA UI, for OpenStack entries.

## Instance configuration

Each `OpenStackClientProviderInstance` declares which fabric namespace the operator publishes inventory into through
the `namespace` property. Create one instance per OpenStack cloud.

The `authURL` property is the Keystone identity endpoint. The `regionName` property selects the OpenStack region. The
optional `identityInterface` property selects the Keystone catalog interface (`public`, `internal`, or `admin`) and
defaults to `public`. These connection fields live under `remoteConnectionDetails`.

`remoteConnectionDetails.authSecretRef` is the name of a Secret in the **EDA core namespace** (the same namespace as
this
CR, typically `eda-system`). The operator accepts OpenStack-style `OS_*` keys or lowercase key names.

Currently there are two supported authentication methods:

- Password authentication — `username` / `password` (or `OS_USERNAME` / `OS_PASSWORD`), plus user domain and optional
  project scope
- Application credentials — `application_credential_id` with `application_credential_secret`, or
  `application_credential_name` with `application_credential_secret` plus `username` and the user domain
  (`user_domain_name` or `user_domain_id` in the Secret, or `domainName` or `domainID` on the instance)

You may set `domainName`, `domainID`, `projectName`, or `projectID` on `remoteConnectionDetails` when those values
are not in the Secret. Spec fields fill empty Secret values; they do not override values that are already present in the
Secret.

`remoteConnectionDetails.tlsVerify` (default `true`) verifies TLS certificates on Keystone and every catalog HTTPS
endpoint. Set it to `false` only for lab clouds. Prefer labeling the OpenStack CA `eda.nokia.com/ca: external` so
trust-manager adds it to `eda-external-trust-bundle`.

`confidenceLevelOffset` adjusts the base confidence of 80 that the operator assigns when it borrows an IP address,
router, or bridge domain from the Networks Client Provider. The result is clamped to `[0, 100]`. The offset range is
`-80` to `80`. See [Client Table records](#client-table-records).

For more information about OpenStack authentication, see the
[upstream documentation](https://docs.openstack.org/python-openstackclient/latest/cli/authentication.html). For an
example Secret for password authentication, see [Create the credential Secret](#create-the-credential-secret).

The `sync` property selects how the operator keeps EDA state aligned with OpenStack. Set `sync.mode` to `Polling`. It is
required, and `Polling` is the only supported mode. Set `sync.polling.fullSyncIntervalSeconds` (required, minimum `1`)
to the full inventory poll interval, in seconds.

When Neutron data alone does not give the IP address, bridge domain, or router of a VM port, the operator borrows the
value from Networks Client Provider rows in the namespace set by the `namespace` property.

## Client Table records

The provider writes two entries on rows of the `networks` Client Table, keyed by MAC, IP, bridge domain, and router:

- `provider-openstack-workload`: one record per VM port and fixed IP.
- `provider-openstack-hypervisor`: one record per compute node interface.

Records built from OpenStack and Cloud Connect data alone have confidence 100. Records with a borrowed value have
confidence 80 adjusted by `confidenceLevelOffset`. A port whose borrow matches more than one row is not published.

## Operational status

The `status.operationalStatus` field reports the health of the operator instance:

- `Pending`: the operator is starting, or is retrying a failed Client Table write.
- `Operational`: the last poll succeeded and all records were written to the Client Table.
- `Error`: the last OpenStack poll failed, or two consecutive Client Table writes failed. `status.errorMessage` gives
  the cause.

A failed Client Table write is retried with backoff, and the status shows `Pending` during the retries. Records from a
partly failed write stay in place until the next successful poll replaces them.

The status also reports:

- `lastSuccessfulSync`: the time of the last successful poll
- `serverCount`, `portCount`, and `segmentCount`: the inventory counts from the latest poll, reset to `0` when a poll
  fails
- `scopedProjectID`, `scopedProjectName`, and `tokenExpiresAt`: the Keystone project that the token is scoped to and
  the token expiry
- A `Ready` condition with the outcome of the latest OpenStack poll, and a `PublishReady` condition with the outcome of
  the latest Client Table write

Failed polls do not immediately change existing Client Table entries. After three consecutive failed polls, the
operator deletes the entries that it wrote on the last successful poll.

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
