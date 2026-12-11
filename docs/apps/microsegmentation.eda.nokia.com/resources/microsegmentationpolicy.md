---
resource_name: MicroSegmentationPolicy
resource_name_plural: microsegmentationpolicies
resource_name_plural_title: Micro Segmentation Policies
resource_name_acronym: MS
crd_path: docs/apps/microsegmentation.eda.nokia.com/crds/microsegmentation.eda.nokia.com_microsegmentationpolicies.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Micro Segmentation Policies

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural ) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

The `MicroSegmentationPolicy` is a granular security policy designed to enforce Zero Trust principles within a network. Unlike traditional perimeter-based security that focuses on protecting the border of a network, microsegmentation divides the internal network into distinct, isolated security segments. This allows for precise control over "east-west" traffic (communication between internal resources), significantly reducing the attack surface and preventing lateral movement by unauthorized users or threats.

* Network-Wide Scope: Instead of being applied to individual ports or interfaces one by one, the policy is defined at the network instance level and can be reused across multiple services.

* Inheritance: Once configured, the policy is automatically inherited by all relevant connection points within that network segment, ensuring there are no "blind spots" in security coverage.

* Network Design Agnostic: Because the policy references `GroupTags` rather than specific VLANs or IP addresses, the policy is updated automatically when group memberships or network configuration changes. 


A `MicroSegmentationPolicy` is an ordered list of `policyEntries` that match certain packets and perform an action for those packets, and that are applied to one or more `serviceTargets` 

## Policy Entries

The `policyEntries` are defined in an ordered list.
Each packet is evaluated on ingress against all `policyEntries` in order. If there is no match, the packet is evaluated against the next entry and so on. Once a packet matches a particular entry, evaluation of the chain ends and the action specified in the entry is performed on the packet. This behavior is identical to [`Filters`](-{{ ref_app_doc('filters', 'filter') }}-)

### Match Criteria
Packets can be matched by their

* Source [`GroupTag`](../resources/grouptag.md) 
* Destination [`GroupTag`](../resources/grouptag.md) 
* Source port
* Destination port
* Protocol 
* IP version 

### Actions
When a packet matches the `matchCriteria` of a `policyEntry`, the following `actions` can be applied to the packet

* Forwarding - Accept or Drop 
* Logging - Logs the packets to the nodes logging facility
* Collect statistics - See [Policy Entry Counters](#dashboards)

## Service Targets
The `MicroSegmentationPolicy` can be applied to one or more services by setting `serviceTargets`. The following type are supported:

* [`VirtualNetworks`](-{{ ref_app_doc('services', 'virtualnetwork') }}-)
* [`BridgeDomains`](-{{ ref_app_doc('services', 'bridgedomain') }}-)
* [`Routers`](-{{ ref_app_doc('services', 'router') }}-)

## Dashboards

Use the **Micro Segmentation Policies** dashboards for operational visibility.

* **Policy Entry Counters** — per-entry match statistics for policies with `collectStats` enabled on a policy entry
* **Node Platform Status** — platform configuration and health for nodes running micro segmentation policies, including LPM source lookup mode, chassis reboot and datapath restart status, and IP LPM route utilization. The platform columns are normalized across SR Linux platform families, so the same view covers 7220 IXR-D2/D3 and 7220 IXR-D4. Useful for:
    * verifying the impact on LPM scale before enabling LPM source lookup, using `ip-lpm-routes` utilization
    * checking whether LPM source lookup mode is enabled and whether a chassis reboot or a datapath restart is required

## Alarms

Micro segmentation can raise the following alarms when a node needs to be rebooted or its datapath restarted in order for the complete microsegmentation configuration to take effect. Both alarms are defined by the Components application and are triggered by platform resource-management state on SR Linux nodes.

| Alarm | Severity | Triggered when | Cleared when |
| ----- | -------- | -------------- | ------------ |
| `NodeRebootRequired` | warning | Node level micro segmentation settings require a chassis reboot to take effect, typically when LPM source lookup mode is required on 7220 IXR-D2/D3 | The node is rebooted and the platform setting is active or the configuration is no longer required. (`chassis-reboot-required` is no longer true under `group-based-policy`, or under `unified-forwarding-resources` on platforms that cannot restart the datapath) |
| `DatapathRestartRequired` | warning | Node level micro segmentation settings require a datapath restart to take effect, typically after `unified-forwarding-resources` `td4-mode` is configured on 7220 IXR-D4 | The datapath is restarted and the platform setting is active or the configuration is no longer required. (`unified-forwarding-resources` `xdp-restart-required` is no longer true) |

Use the **Node Platform Status** [dashboard](#dashboards) or the Alarms view to find affected nodes.

/// admonition | MicroSegmentationPolicies can not be applied in the underlay
    type: info

`MicroSegmentatioPolicies` are not supported in [`DefaultRouters`](-{{ ref_app_doc('routing', 'defaultrouter') }}-).
///

## OS-specific implementation notes

/// admonition | Node reboot required
    type: warning

If an SR Linux device is deployed in a role that requires the source tag to be derived from the lookup of the source IP address in the Longest Prefix Match (LPM) table, the device will automatically be configured to operate in LPM source lookup mode (`platform.resource-management.group-based-policy.lpm-source-lookup`). Changing this setting requires a chassis reboot. EDA raises a **Node Reboot Required** alarm on the affected node. See [Alarms](#alarms) and [Node Platform Status](#dashboards).
///

/// admonition | 7220 IXR-D4 uses a different platform setting
    type: info

7220 IXR-D4 nodes (SR Linux 26.10 and later) do not have the `lpm-source-lookup` setting. For policies applied to a Router, EDA instead configures `platform.resource-management.unified-forwarding-resources.td4-mode` with the value `2`. Changing this setting requires a datapath restart (`tools system app-management application xdp_lc_1 restart`), not a chassis reboot. EDA raises a **Datapath Restart Required** alarm on the affected node. The platform setting for MAC-VRF policies (`mac-lookup`) is the same on all platforms.

The same configuration is selected for 7220 IXR-D5 nodes, but SR Linux does not support it on that platform yet, so the node rejects the configuration. Microsegmentation policies that target a Router on a 7220 IXR-D5 node fail until SR Linux adds support.
///

## Dependencies

A `MicroSegmentationPolicy` must be applied to one or more `serviceTargets` of the following types:

* [`VirtualNetworks`](-{{ ref_app_doc('services', 'virtualnetwork') }}-)
* [`BridgeDomains`](-{{ ref_app_doc('services', 'bridgedomain') }}-)
* [`Routers`](-{{ ref_app_doc('services', 'router') }}-)


These resources should be created first, before creating the `MicroSegmentationPolicy`.

## Referenced resources

### Group Tags
A `MicroSegmentationPolicy` typically refers to [`GroupTags`](../resources/grouptag.md) as source or destination `matchCriteria` in the `policyEntries`.

These resources should be created first, before creating the `MicroSegmentationPolicy`.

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

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
