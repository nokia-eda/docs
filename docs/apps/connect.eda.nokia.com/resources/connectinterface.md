---
resource_name: ConnectInterface
resource_name_plural: connectinterfaces
resource_name_plural_title: Connect Interfaces
resource_name_acronym: CI
crd_path: docs/apps/connect.eda.nokia.com/crds/connect.eda.nokia.com_connectinterfaces.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Connect Interface

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural ) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `ConnectInterface` represents a hypervisor NIC or LAG discovered by a Cloud Connect plugin. Connect Core matches each
`ConnectInterface` to an EDA `Interface` using LLDP identifiers (`chassisId`, `portId`, `systemName`) so the correct
subinterfaces and overlay attachments are configured on the fabric node.

For non-LAG interfaces, the `members` list contains one entry. A LAG interface has multiple members, and the optional
`bond` field describes the compute-side bond.

For details on how Connect Interfaces work within the Cloud Connect architecture, see
the [Cloud Connect user guide](https://docs.eda.dev/user-guide/connect/#connect-interfaces).

/// note | System-managed resource

Plugins create `ConnectInterface` objects automatically. Operators use them to verify discovery and fabric matching.

///

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
