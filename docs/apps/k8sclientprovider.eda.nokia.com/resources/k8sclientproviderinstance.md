---
resource_name: K8sClientProviderInstance
resource_name_plural: k8sclientproviderinstances
resource_name_plural_title: K8s Client Provider Instances
resource_name_acronym: KC
crd_path: docs/apps/k8sclientprovider.eda.nokia.com/crds/k8sclientprovider.eda.nokia.com_k8sclientproviderinstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# K8s Client Provider Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

The K8s Client Provider is an operator that continuously inventories Pods and Kubernetes nodes. It authenticates to the
cluster API using a Kubernetes Secret, watches Pods, NetworkAttachmentDefinitions, and kubernetes-nmstate
`NodeNetworkState`, and correlates attachments with EDA services topology to produce `networks` Client Table records.

Each pod record includes the Pod MAC and IP address, the [`BridgeDomain`](-{{ ref_app_doc ('services',
'bridgedomain') }}-) through which the attachment is reachable, the namespace-qualified Pod name, the Kubernetes node
that hosts the Pod, and the host interface used by the attachment. Pods with more than one network attachment appear as
multiple records, one per attachment and IP.


The operator is opt-in: it does not run until a `K8sClientProviderInstance` CR is created. Create the CR in the EDA core
namespace. Each instance connects to one Kubernetes cluster, monitors a single EDA namespace, and spawns one operator
pod. Discovered endpoints are written to the `networks` Client Table in that namespace. The short name is `k8scp`, for
example `kubectl get k8scp -n eda-system`.

/// note | Viewing discovered endpoints

Use the **Discovered Networks Endpoints** dashboard in the EDA UI to browse the client table populated by the K8s
Client Provider and the [`Networks Client Provider`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-).

///

## Usage

### Prerequisites

Before you deploy the K8s Client Provider, ensure that:

* A [`NetworksClientProviderInstance`](-{{ ref_app_doc ('networksclientprovider', 'networksclientproviderinstance') }}-)
  monitors the EDA namespace that you set in the instance's `namespace` property. Hypervisor records are only written
  on rows that the Networks Client Provider discovered, and without Cloud Connect, pod records also depend on those
  rows.
* kubernetes-nmstate is installed on the target cluster
* You have a token with the permissions listed in [Instance configuration](#instance-configuration)

Optionally, install the [Cloud Connect Core](https://docs.eda.dev/user-guide/connect/cloud-connect-installation/)
application in EDA and the [Kubernetes plugin](https://docs.eda.dev/user-guide/connect/kubernetes/installation/) on the
target cluster. The provider then takes the `BridgeDomain` and router of each attachment from Cloud Connect. See
[Running without Connect](#running-without-connect).

### Create the token Secret

Create a `Secret` in the `eda-system` namespace. The Secret must contain the token in the `usertoken` key.

/// tab | YAML

```yaml
-{{ include_snippet("k8sclientprovider-secret") }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet("k8sclientprovider-secret") }}-
EOF
```

///

/// warning | Mandatory label
Secrets used by EDA must have the `eda.nokia.com/backup: "true"` label.
///

### Create the instance

Create the `K8sClientProviderInstance` in the EDA UI under
**System Administration > Client providers > K8s client providers**, or apply the resource from [Examples](#examples)
with the Kubernetes API. Replace the example values with values for your deployment.

Create the instance and its Secret in `eda-system`. Set the instance's `namespace` property to the EDA namespace that
holds the fabric where the Kubernetes workloads are attached. Keep `remoteConnectionDetails.tlsVerify` set to `true`
for production clusters.

### Verify the installation

Verify that the operator pod is running:

```bash
kubectl get pods -n eda-system | grep k8s-client-provider
```

Check the instance status:

```bash
kubectl get k8scp -n eda-system \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.operationalStatus,ERROR:.status.errorMessage
```

The status is `Operational` when the operator has reconciled all Nodes and Pods with Multus networks. For the meaning
of each status value, see [Status](#status).

Then check the `.namespace.clienttables.v1.networks.v1` client table, or the **Discovered Networks Endpoints** dashboard
in the EDA UI, for Kubernetes entries.

## Instance configuration

Each `K8sClientProviderInstance` declares which EDA namespace the operator publishes inventory into through the
`namespace` property. Create one instance per Kubernetes cluster.

The `authSecretRef` under `remoteConnectionDetails` refers to a `Secret` in the EDA core namespace. The Secret must
contain a `usertoken` key with a token that can get, list, and watch these resources on the target cluster:

- Pods and Nodes
- `NetworkAttachmentDefinition` (`k8s.cni.cncf.io`)
- `NodeNetworkState` (`nmstate.io`)
- `ConnectNetworkAttachmentStatus` and `ConnectNetworkDefinition` (`connect.eda.nokia.com`), only when Connect is
  installed on the target cluster

On OpenShift, the token also needs `get` on `clusterversions` (`config.openshift.io`) so `k8sVersion` reports the
OpenShift release. Without it, the cluster is reported as Kubernetes. The operator checks for this API once per start.

For an example Secret, see [Create the token Secret](#create-the-token-secret).

Remote connection (`remoteConnectionDetails`):

- `clusterURI` is the Kubernetes API URL, including the `http://` or `https://` scheme and optional port.
- `authSecretRef` is the credential Secret name (see above).
- `tlsVerify` (default `true`) verifies the API server certificate. Set `false` only for lab clusters. Prefer labeling
  the API CA `eda.nokia.com/ca: external` so trust-manager adds it to `eda-external-trust-bundle`. When verification is
  enabled, the operator uses that mounted bundle (path `/var/run/eda/tls/external/trust`) and falls back to the system
  trust store if the mount is missing or empty. A change to the bundle applies without a restart: the operator
  reconnects to the cluster API and verifies it against the new bundle. Do not put CA certificates on the instance CR.

`confidenceLevelOffset` adjusts the confidence of borrowed and hypervisor records (−80…80, default `0`). Base
confidence for these records is 80, and the result is clamped to `[0, 100]`. See
[Client Table records](#client-table-records).

`logLevel` sets the provider pod's log verbosity: `error`, `warn`, `info` (default), `debug`, or `trace`. Changing it
restarts the pod. Use `debug` while troubleshooting; it logs every client table write.

Some changes are not reported by Kubernetes watches. `resyncIntervalSeconds` (default `30`, minimum `1`) indicates how
often, in seconds, Nodes and Pods with Multus networks are checked for these changes. Changing it restarts the pod.

Pods without the `k8s.v1.cni.cncf.io/networks` annotation publish nothing and are not reconciled, and pod status
changes are ignored, so pod churn elsewhere in the cluster does not load the operator.

## Running without Connect

At startup the operator checks whether the target cluster serves `connectnetworkattachmentstatuses` in
`connect.eda.nokia.com/v1`. When it does not, the operator does not watch Connect resources and borrows the bridge
domain and router of each attachment from Networks Client Provider rows that match the pod MAC, IP, and VLAN. Pods are
published once a single matching row exists. The check runs once per operator start, so restart the operator pod after
installing or removing Connect on the target cluster.

## Client Table records

The provider writes two entries on rows of the `networks` Client Table, keyed by MAC, IP, bridge domain, and router:

- `provider-k8s-workload`: one record per pod attachment.
- `provider-k8s-hypervisor`: one record per node interface whose MAC matches an existing row.

Records with all key parts from Kubernetes and Cloud Connect have confidence 100. Records with a borrowed value, and
hypervisor records, have confidence 80 adjusted by `confidenceLevelOffset`.

## Status

`status.operationalStatus` reports the instance health and `status.errorMessage` explains an `Error`.

- `Pending`: the operator has started and is still reconciling the Nodes, and the Pods with Multus networks, that
  existed at startup.
- `Operational`: each of those has been reconciled once and no error is active.
- `Error`: configuration, the target cluster, or EDA state access fails.

Errors are classified as follows:

- Configuration errors and target cluster authentication, authorization, and certificate failures set `Error`
  immediately. The message names the fix, for example checking the `authSecretRef` token or adding the cluster CA to
  `eda-external-trust-bundle`.
- Other failures, such as an unreachable API server or a failed EDA state write, set `Error` after two consecutive
  failures. Retries back off from 1 second up to 2 minutes.
- When several errors are active, configuration and credential errors are reported first; otherwise the messages are
  joined with `; `.

The operator checks the target cluster API every 30 seconds and returns to `Operational` once all errors clear. When the
target cluster is unreachable at startup, the operator stays running in `Error` instead of restarting. Waiting for
Multus, Connect, or nmstate data on a pod does not change the status.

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
