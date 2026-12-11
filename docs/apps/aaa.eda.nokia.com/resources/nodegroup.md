---
resource_name: NodeGroup
resource_name_plural: nodegroups
resource_name_plural_title: Node Groups
resource_name_acronym: NG
crd_path: docs/apps/aaa.eda.nokia.com/crds/aaa.eda.nokia.com_nodegroups.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Node Group

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

A `NodeGroup` defines what a user can or cannot do. It is a set of rules for all users that belong to the `NodeGroup`, where each rule consists of a state path or command and an action. 

/// admonition | Rule ordering
    type: warning

The order in which the rules appear may matter, depending on the operating system. On SR Linux and Cumulus, rules are path-based: the switch picks the best-matching path (not the rule’s position in the list), but path syntax and NVUE vs SR Linux models differ. On SR OS and EOS, rules are tried in list order and the first match applies.
///

Each rule in the list matches a particular operating system. If the deploy target of the `NodeGroup` does not match the operating system of that rule, the rule will not be configured on the node. The syntax of the rule should match the target operating system. On which nodes a `NodeGroup` is deployed is determined by [AuthenticationPolicy](authenticationpolicy.md) and [ServerGroup](servergroup.md) resources or by `NodeUser` group bindings.

/// admonition | State paths vs commands
    type: info

Rules are either command-based or path-based. Commands match what the user types in the CLI (SR OS and Arista EOS). Paths match configuration or NVUE command paths (SR Linux and Cumulus). The behavior and syntax of the rules depend on the operating system that the rule targets. Examples are provided below.
///

### Superuser

When `superuser` is `true`, EDA treats members of the group as full administrators on the node. Use scoped `rules` when you need operators with limited access instead.

### TACACS privilege level

The privilege level in `tacacs` ties this group to a TACACS+ privilege level returned at login when privilege-level authorization is enabled on the serving [`ServerGroup`](servergroup.md). Each level the server may return maps to its own `NodeGroup` with a matching value in `tacacs`.

### Examples by operating system

/// tab | SR OS

SR OS does authorization through configuration profiles, where each rule matches a specific command. The example below allows users assigned to this group to access the interface if-1/1/c1/1, but no others.

```
apiVersion: aaa.eda.nokia.com/v1alpha1
kind: NodeGroup
metadata:
  name: my-sros-node-group
  namespace: eda
spec:
  rules:
    - action: Read
      match: configure router Base interface if-1/1/c1/1-1
      operatingSystem: sros
    - action: Deny
      match: configure router Base interface
      operatingSystem: sros
  services:
    - CLI
  superuser: false
```

Example execution (both interfaces exist)

```
[gl:/configure]
A:operator@leaf-2# info router interface "if-1/1/c1/1-1"
    admin-state enable
    port 1/1/c1/1:1
<...snipped...>

[gl:/configure]
A:operator@leaf-2# info router interface "if-1/1/c1/2-1"

[gl:/configure]
A:operator@leaf-2#

[gl:/configure]
A:operator@leaf-2# /show router interface
MINOR: MGMT_CORE #2020: Permission denied - unauthorized use of 'interface'
```

///
/// tab | SR Linux

SR Linux does authorization through configuration roles, where each rule matches a state path. The example below allows users assigned to this group to access the interface ethernet-1/1, but no others.

```
apiVersion: aaa.eda.nokia.com/v1alpha1
kind: NodeGroup
metadata:
  name: my-srl-node-group
  namespace: eda
spec:
  rules:
    - action: Read
      match: interface ethernet-1/1
      operatingSystem: srl
    - action: Deny
      match: interface *
      operatingSystem: srl
  services:
    - CLI
  superuser: false
```

Example execution (both interfaces exist)

```
--{ + running }--[  ]--
A:operator@leaf-1# info / interface ethernet-1/1
    admin-state enable
    vlan-tagging true
    subinterface 1 {
        admin-state enable
<...snipped...>

--{ + running }--[  ]--
A:operator@leaf-1# info / interface ethernet-1/2

--{ + running }--[  ]--
A:operator@leaf-1# /show interface brief | as json
{
  "IfBrief": [
    {
      "Port": "ethernet-1/1",
      "Admin State": "enable",
      "Oper State": "up",
      "Speed": "100G"
    }
  ]
}
```

///
/// tab | Cumulus

On Cumulus nodes, rules with `operatingSystem: cumulus` determine what members may read or change. Use NVUE-style path strings in `match`. Each `NodeUser` gets one effective authorization profile from their bound groups.

/// admonition | Service authorization on Cumulus
    type: info

Per-user service access is not configurable on Cumulus using the `NodeGroup` resource. The `services` property is ignored when that group is deployed on a Cumulus node.
///

The example below allows read-write under `/interface/` and `/system/`, and denies `/system/aaa/`.

```
apiVersion: aaa.eda.nokia.com/v1
kind: NodeGroup
metadata:
  name: my-nodegroup
  namespace: eda
spec:
  rules:
    - action: ReadWrite
      match: /interface/
      operatingSystem: cumulus
    - action: ReadWrite
      match: /system/
      operatingSystem: cumulus
    - action: Deny
      match: /system/aaa
      operatingSystem: cumulus
    - action: Deny
      match: /
      operatingSystem: cumulus
  services:
    - CLI
  superuser: false

```

Example execution:
```
my-operator@leaf1:mgmt:~$ nv show system
                   operational          applied
-----------------  -------------------  -------
uptime             0:13:59                     
hostname           leaf1                leaf1  
fqdn               leaf1                       
product-name       Cumulus Linux               
contact                                        
location                                       
dns                                            
  domain                                       
date-time                                      
  local-time       2026-11-13 01:23:26         
  timezone         Etc/UTC              Etc/UTC
health                                         
  status           Not OK                      
version                                        
  product-release  5.16.5                      
global                                         
  system-mac       00:00:00:00:00:00    auto   
  anycast-mac      none                 none   
my-operator@leaf1:mgmt:~$ nv show system aaa
Error: No permission to execute this command.
my-operator@leaf1:mgmt:~$ nv show platform
Error: No permission to execute this command.
```

///
/// tab | Arista EOS

On EOS nodes, `spec.rules` with `operatingSystem: eos` define which CLI commands members may run. Each `NodeUser` is assigned one role. Set `groupName` when the role name on the switch should differ from the resource name.

/// admonition | Service authorization on Arista EOS
    type: info

Per-user service access is not configurable on Arista EOS using the `NodeGroup` resource. The `services` property is ignored when that group is deployed on an Arista EOS node.
///

The example below defines an operator role for users in this group.

```
apiVersion: aaa.eda.nokia.com/v1
kind: NodeGroup
metadata:
  name: fabric-operators
  namespace: eda
spec:
  groupName: fabric-operators
  services:
    - CLI
  superuser: false
  rules:
    - action: ReadWrite
      operatingSystem: eos
      match: show .*
    - action: Deny
      operatingSystem: eos
      match: bash|python-shell
    - action: Read
      operatingSystem: eos
      match: interface Ethernet
    - action: ReadWrite
      operatingSystem: eos
      match: enable
    - action: ReadWrite
      operatingSystem: eos
      match: configure
    - action: ReadWrite
      operatingSystem: eos
      match: hostname
    - action: ReadWrite
      operatingSystem: eos
      match: commit
    - action: ReadWrite
      operatingSystem: eos
      match: end|exit
```

Example execution:

```
leaf2#show hostname
Hostname: leaf2
FQDN:     leaf2
leaf2#bash
% Authorization denied for command 'bash'
leaf2#show ip int br
                                                                                  Address
Interface            IP Address           Status       Protocol            MTU    Owner  
-------------------- -------------------- ------------ -------------- ----------- -------
Ethernet1/2          unassigned           up           up                 1500           
Ethernet1/3          unassigned           up           up                 1500           
Ethernet1/4          unassigned           up           up                 1500           
Ethernet1/5          unassigned           up           up                 1500           
<...snipped...>
Management1          192.168.0.6/16       up           up                 1500
```

///

## OS-specific implementation notes

The privilege level in `tacacs` behaves as follows on each operating system.

### SR Linux

When privilege-level authorization is enabled on a TACACS+ [`ServerGroup`](servergroup.md), the node maps each level the server returns to the `NodeGroup` whose `tacacs` privilege level matches. Lower levels are cumulative: a user at level 5 also receives the rules from groups defined for levels below 5.

### SR OS

With privilege-level authorization on the server group, each returned level maps to the local profile for the matching `NodeGroup`. Only that profile's rules apply, lower levels are treated as completely separate profiles.

### Arista EOS

TACACS+ privilege-level authorization is not supported.

### Cumulus

TACACS+ privilege-level authorization is not supported.

## Referenced resources

No resource types are referenced during the creation of a `NodeGroup`. A `NodeGroup` may be referenced by [ServerGroup](servergroup.md) resources (via `nodeGroupSelectors` or `nodeGroups`) to indicate that the group should be deployed on the same nodes where that [`ServerGroup`](servergroup.md) is used for authentication.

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
