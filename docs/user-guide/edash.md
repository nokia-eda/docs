# EDASH

**EDASH**, or EDA shell, is an interactive shell environment accessible from the EDA UI whose primary function is to use [edactl](./command-line-tools.md#edactl) and to open SSH sessions to EDA-managed nodes.

When you click the **EDASH** icon in the title bar, a console is displayed with a single terminal session open, by default.

-{{image(url="../graphics/edash.png", title="EDASH", shadow=true, padding=20)}}-

/// Admonition | Note
    type: subtle-note
Drag the floating console to reposition it, and resize it as necessary.
///

Table: Elements of the EDASH console

|#|Name|Function|
|-|----|--------|
|1|**EDASH** icon|Click to open the console, and click again to minimize it.|
|2|Terminal session controls|<ul><li>Click the plus icon to open an additional terminal session in a separate tab.</li><li>Click the bin icon to end all open terminal sessions and discard any file changes.</li></ul>|
|3|Console controls|<ul><li>Click the fullscreen icon to maximize the console and the minimize icon to revert the console back to its previous size and location.</li><li>Click the dock icon to anchor the console to the bottom of the Nokia EDA UI and the undock icon to revert the console back to its previous size and location.</li></ul>|
|4|**X**|Click to minimize the console.|
|5|Command prompt|Enter a command here, and press **Enter** on your keyboard to execute it.|

## Available tools

From **EDASH** you can use CLI tools including, but not limited to:

  - `edactl`
  - `kubectl`
  - `yq`
  - `ping`
  - `vi`/`vim`
  - `curl`
  - `wget`
  - `tmux`

## Access control

Users with the `edash/connect` [core access item](./security/user-management.md#core-access-items) in a ClusterRole are permitted to use **EDASH**.

### edactl

Unlike the EDA toolbox pod used by system administrators, **EDASH** does not have access to internal certificates for authentication. All `edactl` requests from **EDASH** are authenticated and authorized based on the user's roles.
OAuth access token from the user's UI session are automatically configured in `edactl` when using **EDASH**.

/// details | OAuth authenticated edactl limitations
    type: text

Some `edactl` commands are only available when authenticating with an internal EDA TLS certificate. Such commands are usable in the EDA toolbox, but not in **EDASH**.

Currently, the following commands are not supported in **EDASH**:

  - `edactl aaa {command}`
  - `edactl branch {command}`
  - `edactl certificates {command}`
  - `edactl dhcp {command}`
  - `edactl edash {command}`
  - `edactl edge-if-ping {command}`
  - `edactl git` (except for `edactl git revert`)
  - `edactl i18n {command}`
  - `edactl intent {command}`
  - `edactl labels {command}`
  - `edactl namespace {command}` (except for `edactl namespace stats`)
  - `edactl pipeline {command}`
  - `edactl platform {command}`
  - `edactl sdk {command}`
  - `edactl sharedstorage {command}`
  - `edactl template {command}`
  - `edactl testman {command}`
///

### Node SSH

Users can open an SSH connection to a node either by entering the `edactl node ssh` command in an **EDASH** terminal or by selecting the **SSH** option in the node's **Actions menu** in the EDA UI.

**EDASH** users are prompted for their node credentials to establish the SSH session. For security and auditing purposes, `edactl` running in **EDASH** cannot automatically log in to the node using the credentials configured in the NodeProfile.

### gNOI services

Some `edactl` commands use gNOI remote procedure calls (RPCs), proxied through EDA using the NodeProfile credentials, to authenticate on the node. For example, `edactl node cp` uses the gNOI File service's `put` and `get` RPCs to copy files to and from the node.

EDA users can be permitted to use these RPCs by assigning the relevant [core access items](./security/user-management.md#core-access-items) in a ClusterRole or Role.

The following core access items provide access to specific RPCs, using the format `gnoi/{service}/{rpc}`:

  - `gnoi/file/get`
  - `gnoi/file/put`
  - `gnoi/file/remove`
  - `gnoi/file/stat`
  - `gnoi/system/ping`
  - `gnoi/system/reboot`
  - `gnoi/system/switchcontrolprocessor`
  - `gnoi/system/traceroute`

All other gNOI RPCs require the user to have the core access item `gnoi/all`.

### Kubernetes API

**EDASH** includes the `kubectl` command but does not provide credentials for the EDA cluster Kubernetes API. If a user wants to use `kubectl` in **EDASH**, they must provide their own Kubernetes configuration file.

## Storage

**EDASH** pod storage is not persistent. Any files created or modified are lost when the **EDASH** pod is deleted.

## Administration

EDA administrators can manage individual **EDASH** instances with `edactl` and configure cluster-wide **EDASH** settings in `EngineConfig`.

### Managing EDASH instances with edactl

Each **EDASH** instance is tied to a user UUID, and each UUID corresponds to a maximum of one running instance.

Table: EDASH edactl commands

|Command|Effect|Information|
|-------|------|-----------|
|`edactl edash create --uuid <uuid>`|Returns the deployment name for the specified UUID.|Use to create an instance for a UUID. If the specified UUID already has an instance, the command returns an error.|
|`edactl edash list`|Lists every instance with a deployment.|An instance that was created but is still queued on the launcher is not listed until the deployment exists.|
|`edactl edash status --uuid <uuid>`|Returns the status of the instance for the specified UUID.|Use to check instance readiness, even if it is queued on the launcher. The command fails when the specified UUID has no instance.|
|`edactl edash stop --uuid <uuid>`|Terminates the instance for the specified UUID.|To stop every instance deployment, use `edactl edash stop --all`.|
|`edactl edash subscribe --uuid <uuid> --subscriber <name>`|Registers an active subscriber for an instance with the specified UUID.|While this command runs, the idle timer is prevented from stopping the instance, unless the command is terminated (for example with `Ctrl+c`). The command fails when the specified UUID has no instance.|

### Configuring EDASH in EngineConfig

Cluster-wide **EDASH** settings are stored in `spec.edash` in the `EngineConfig` resource.

In addition to pod cpu and memory limits, administrators should understand `inactivityTimeout` and `sizeLimit`.

|Field|Description|Values|
|-----|-----------|------|
|`inactivityTimeout`|How long an instance without subscribers may run before it is stopped automatically. An instance is idle for this timer only when there are no subscriber rows for a given UUID. The UI writes a subscriber row per open **EDASH** terminal. Polling `edactl edash status` does **not** reset or extend the idle timer.|<ul><li>If the field is empty or omitted, the default is `96h`.</li><li>Set to `0s` to disable automatic idle termination; instances will stay up until stopped explicitly.</li><li>An invalid value causes the field to default to `96h`.</li></ul>|
|`sizeLimit`|Maximum size of the memory-backed volume mounted at `/eda` in each **EDASH** instance. The size limit applies to the writable `/eda` volume in the pod, not to the read-only tools layer copied from the image.|If the field is empty or invalid, the default is `10Gi`.|
