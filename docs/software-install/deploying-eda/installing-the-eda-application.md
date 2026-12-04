# Installing the Nokia EDA application

Nokia EDA application installation is performed using the playground repository [cloned during the preparation phase](../preparing-for-installation.md#download-the-nokia-eda-installation-playground).

## Customizing the installation

The [Kpt][kpt-home] Kubernetes package manager is used to configure and install Nokia EDA components. As any other package manager, kpt packages can be customized to allow users to customize the installation according to their needs.

[kpt-home]: https://kpt.dev

### Preferences file

The most common customization options are provided in the [`prefs.mk`][prefs-file] preferences file you find at the playground directory's root.

[prefs-file]: https://github.com/nokia-eda/playground/blob/main/prefs.mk

This file contains customization parameters that you can set to adjust the essential installation parameters, such as the Nokia EDA version to install, the installation components to include, the Kubernetes namespace where Nokia EDA components are installed, proxy settings, the reachability settings for the Nokia EDA cluster, and so on.  
You will find the list of all the available parameters in the section below.

/// details | Customizable parameters in the `prefs.mk` file:
    type: subtle-note

/// html | table
//// html | th[style='text-align: center;']
Parameter
////
//// html | th[style='text-align: center;']
Description
////

//// html | tr
///// html | td[colspan="2"]
<h4>Namespace settings for EDA components</h4>
/////
////

//// html | tr
///// html | td[style='white-space: nowrap;']
`EDA_CORE_NAMESPACE`
/////
///// html | td
Sets the kubernetes namespace where the Nokia EDA core components are installed.

Default: `eda-system`
/////
////

//// html | tr
///// html | td
`EDA_USER_NAMESPACE`
/////
///// html | td
Sets the kubernetes and Nokia EDA namespace where the user components are installed.

Default: `eda`
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>Version selection for Nokia EDA packages</h4>
/////
////

//// html | tr
///// html | td
`EDA_CORE_VERSION`
/////
///// html | td
Version of the Nokia EDA core components to install.

Defaults to the latest stable version.
/////
////

//// html | tr
///// html | td
`EDA_APPS_VERSION`
/////
///// html | td
Version of the Nokia EDA applications to install.

Defaults to the latest stable version.
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>KinD cluster options</h4>
/////
////

//// html | tr
///// html | td
`NO_KIND`
/////
///// html | td
When set to any non-zero value will skip the KinD cluster deployment used for lab/demo installations.  
Must be set to `yes` for production installation.
/////
////

//// html | tr
///// html | td
`KIND_CONFIG_FILE`
/////
///// html | td
Path to the KinD configuration file.

Default: `configs/kind.yaml` - the path to the KinD configuration file in the playground directory.
/////
////

//// html | tr
///// html | td
`KIND_CLUSTER_NAME`
/////
///// html | td
Name of the KinD cluster.

Default: `eda-demo`.
/////
////

//// html | tr
///// html | td
`KIND_API_SERVER_ADDRESS`
/////
///// html | td
IP address to use for the KinD API server. If you want to reach your cluster from outside of the host machine, you must set this to the IP address of the host machine.

Default: `127.0.0.1`.
/////
////

//// html | tr
///// html | td
`NO_HOST_PORT_MAPPINGS`
/////
///// html | td
When set to `yes` will not create the extra port mappings in the KinD cluster and will not create the nodePort service to expose the Nokia EDA UI/API.

Default: variable is not set. Results in port mappings and nodePort service being created.
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>Cluster reachability settings</h4>
/////
////

//// html | tr
///// html | td
`METALLB_VIP`
/////
///// html | td
Specifies the VIP address of your Nokia EDA deployment. Make sure to use a CIDR format, preferably as a /32 (or /128 for an IPv6 VIP).

If you use two networks, this VIP address must be the one used on the fabric management network. ​​If you use a single network, this setting must match the VIP address used for `​EXT_DOMAIN_NAME​` FQDN or IP.​

Example: `203.0.113.10/32`
/////
////

//// html | tr
///// html | td
`EXT_DOMAIN_NAME`
/////
///// html | td
The FQDN that resolves to the Nokia EDA VIP or the VIP itself.

This value must be the FQDN or VIP address that is used to access the UI. If you use two networks, this value must be the FQDN or IP address of the OAM network.
/////
////

//// html | tr
///// html | td
`EXT_HTTP_PORT`
/////
///// html | td
The HTTP port that the Nokia EDA UI/API should use to redirect to HTTPS.  
Set to 80.
/////
////

//// html | tr
///// html | td
`EXT_HTTPS_PORT`
/////
///// html | td
The HTTPS port on which the Nokia EDA UI/API listens.  
Set to 443.
/////
////

//// html | tr
///// html | td
`EXT_IPV4_ADDR`
/////
///// html | td
The IPv4 IP address used as the VIP address.

If you use two networks, this VIP address must be the one used on the fabric management network.​ ​If you use a single network, this VIP address must be the VIP that matches your ​EXT_DOMAIN_NAME​ FQDN (or IP address).
/////
////

//// html | tr
///// html | td
`EXT_IPV6_ADDR`
/////
///// html | td
The IPv6 IP address used as the VIP.

If you use two networks, this VIP address must be the one used on the fabric management network.​ ​If you use a single network, this VIP address must be the VIP that matches your ​EXT_DOMAIN_NAME​ FQDN (or IP address).
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>Proxy settings</h4>
/////
////

//// html | tr
///// html | td
`HTTPS_PROXY`  
and `https_proxy`
/////
///// html | td
Optional: The proxy address for the HTTPS proxy.
/////
////

//// html | tr
///// html | td
`HTTP_PROXY`  
and `http_proxy`
/////
///// html | td
Optional: The proxy address for the HTTP proxy.
/////
////

//// html | tr
///// html | td
`NO_PROXY`  
and `no_proxy`
/////
///// html | td
Optional: The list of IP addresses, IP ranges and hostnames that should not be proxied.
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>Asset host settings</h4>
/////
////

//// html | tr
///// html | td
`USE_ASSET_HOST`
/////
///// html | td
Must be set to `1` for an air-gapped installation and set to `0` for an Internet-based installation. `0` is the default value if not set.
/////
////

//// html | tr
///// html | td
`ASSET_HOST`
/////
///// html | td
The IP address of the Assets VM for the air-gapped installation.
/////
////

//// html | tr
///// html | td
`SHIPYARD_V1`
/////
///// html | td
Set to `1` when the Assets VM was deployed with an `edaadm` release before v5.0.0, or was booted during a previous installation and not redeployed. The playground then looks up Git repositories under `/git/<git username>`. Leave unset for an Assets VM deployed with `edaadm` v5.0.0 or later. A software upgrade does not redeploy the Assets VM.
/////
////

//// html | tr
///// html | td
`ASSET_HOST_GIT_ORG`
/////
///// html | td
The Git path segment after `/git/`. Defaults to `eda`, the Forgejo organization (`FORGEJO_EDA_ORG_NAME`) of an Assets VM deployed with `edaadm` v5.0.0 or later. Set this when that organization was changed. Ignored when `SHIPYARD_V1` is set.
/////
////

//// html | tr
///// html | td
`ASSET_HOST_GIT_USERNAME`
/////
///// html | td
The username for the git server running on the Asset VM. Must match the Git server username of the [assets host services](../air-gapped/assets-vm.md#customizing-the-assets-host-services), which is `eda-admin` by default for an Assets VM deployed with `edaadm` v5.0.0 or later, and `eda` for an earlier `edaadm` release or an Assets VM that was booted during a previous installation.
/////
////

//// html | tr
///// html | td
`ASSET_HOST_GIT_PASSWORD`
/////
///// html | td
The password for the git server running on the Asset VM. Must match the Git server password of the [assets host services](../air-gapped/assets-vm.md#customizing-the-assets-host-services), which is `eda-admin` by default for an Assets VM deployed with `edaadm` v5.0.0 or later, and `eda` for an earlier `edaadm` release or an Assets VM that was booted during a previous installation.
/////
////

//// html | tr
///// html | td
`ASSET_HOST_ARTIFACTS_USERNAME`
/////
///// html | td
The username for the artifact server running on the Asset VM. Must match the artifacts username of the [assets host services](../air-gapped/assets-vm.md#customizing-the-assets-host-services), which is `eda` by default.
/////
////

//// html | tr
///// html | td[style='white-space: nowrap;']
`ASSET_HOST_ARTIFACTS_PASSWORD`
/////
///// html | td
The password for the artifact server running on the Asset VM. Must match the artifacts password of the [assets host services](../air-gapped/assets-vm.md#customizing-the-assets-host-services), which is `eda` by default.
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>KPT settings</h4>
/////
////

//// html | tr
///// html | td
`KPT_SETTERS_FILE`
/////
///// html | td
Advanced configuration file for kpt.
/////
////

//// html | tr
///// html | td
`KPT_LIVE_INIT_FORCE`
/////
///// html | td
Set to `1` to ignore if a kpt package was already initialized against a cluster. Results in an overwrite of the existing inventory (resource group).

Default: `0`
/////
////

//// html | tr
///// html | td
`KPT_INVENTORY_ADOPT`
/////
///// html | td
Set to `1` to adopt already applied and unmanaged resources that the kpt package is trying to clear, it will update/reconcile any differences.

Default: `0`
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>External packages settings</h4>
/////
////

//// html | tr
///// html | td
`NO_CERT_MANAGER_INSTALL`
/////
///// html | td
Set to `yes` to skip the installation of the Cert Manager package. This is useful if you want to use an existing Cert Manager running in the `cert-manager` namespace.

Default: unset - the Cert Manager package is installed.
/////
////

//// html | tr
///// html | td
`NO_CSI_DRIVER_INSTALL`
/////
///// html | td
Set to `yes` to skip the installation of the Cert Manager's CSI driver. This is useful if you want to use an existing Cert Manager CSI driver running in the `cert-manager` namespace.

Default: unset - the Cert Manager CSI driver package is installed.
/////
////

//// html | tr
///// html | td
`NO_EDA_ISSUER_API_INSTALL`
/////
///// html | td
Set to `yes` to skip the installation of the certificate issuers for Nokia EDA.

Default: unset - the Nokia EDA certificate issuers are installed.
/////
////

//// html | tr
///// html | td[colspan="2"]
<h4>Other settings</h4>
/////
////

//// html | tr
///// html | td
`LLM_API_KEY`
/////
///// html | td
**Deprecated:** Use the [LLM Provider resource](../../user-guide/ask-eda.md#llm-providers) instead.
Optional: The OpenAI API key for the Nokia EDA Natural Language Query functionality.
/////
////

//// html | tr
///// html | td
`SINGLESTACK_SVCS`
/////
///// html | td
Optional: Indicates that internal services should be single stack instead of dual stack, if Kubernetes is dual stack.  
Boolean.
/////
////

//// html | tr
///// html | td
`SIMULATE`
/////
///// html | td
Specifies if the Nokia EDA deployment is to manage simulated workloads (Digital Sandbox) or real hardware.

Values:

- `true` - Nokia EDA installation will manage only simulated nodes (Digital Sandbox)
- `false` - Nokia EDA installation will manage only real hardware nodes.

By default, this parameter is set to `true` if the parameter is not provided in the file.

////// caution
The simulation mode can't be changed post-install.
//////
/////
////

///

///

You can find examples of the `prefs.mk` file contents for Internet-based and air-gapped installations for your reference:

/// tab | Internet-based installation

```makefile
--8<-- "docs/software-install/resources/prefs-example.mk"
```

///
/// tab | Air-gapped installation

This example uses a [single Assets Host](../air-gapped/uploading-assets.md#uploading-assets-to-a-single-assets-host) to host the container registry, git server and web server.

```makefile title="Air-gapped installation using a single Assets Host"
--8<-- "docs/software-install/resources/prefs-example.mk"
USE_ASSET_HOST=1
ASSET_HOST=192.0.2.228
B64_ASSET_HOST_GIT_USERNAME="ZWRhLWFkbWlu"
B64_ASSET_HOST_GIT_PASSWORD="ZWRhLWFkbWlu"
B64_ASSET_HOST_ARTIFACTS_USERNAME="ZWRh"
B64_ASSET_HOST_ARTIFACTS_PASSWORD="ZWRh"
```

/// admonition | Git credentials
    type: note

The example shows the default Git credentials (`eda-admin`) of an Assets VM deployed with `edaadm` v5.0.0 or later. The repositories are in the Forgejo organization `eda`, so leave `SHIPYARD_V1` unset. For an earlier `edaadm` release, or an Assets VM that was booted during a previous installation and not redeployed, the Git credentials are `eda`/`eda` and the repositories are under `/git/<git username>`. Use `ZWRh` for both `B64_ASSET_HOST_GIT_USERNAME` and `B64_ASSET_HOST_GIT_PASSWORD`, and set `SHIPYARD_V1=1`. Upgrading EDA does not change an existing Assets VM.
///

///

### Kpt setters

For the most part, the `prefs.mk` file is just a hand-picked selection of the most common customization options that the installation procedure passes over to the Kpt package manager.

In Kpt, the customization of packages is done by setting the values of the parameters marked with the `kpt-set` annotation. Consider the [Catalog manifest](https://github.com/nokia-eda/kpt/blob/main/eda-kpt-base/appstore-gh/catalog.yaml) from the `eda-kpt-base` package:

```yaml hl_lines="8"
apiVersion: appstore.eda.nokia.com/v1
kind: Catalog
metadata:
  name: eda-catalog-builtin-apps
  namespace: eda-system # kpt-set: ${EDA_CORE_NAMESPACE}
spec:
  title: EDA built in apps catalog
  remoteURL: https://github.com/nokia-eda/catalog.git # kpt-set: ${APP_CATALOG}
  authSecretRef: gh-catalog
```

The `# kpt-set: ${APP_CATALOG}` annotation indicates that the `.spec.remoteURL` value of the manifest can be overwritten using the `APP_CATALOG` Kpt setter.

When you use the `prefs.mk` file and set the values for the variables exposed there you essentially provide the Kpt setters values, that will be used to customize the Kpt packages during the installation. However, the `prefs.mk` file exposes only a limited set of variables, while there are many more Kpt setters available in the Nokia EDA Kpt packages.

Nokia EDA uses three Kpt packages published in the [`nokia-eda/kpt`][kpt-repo] repository:

[kpt-repo]: https://github.com/nokia-eda/kpt

- `eda-external-packages` - the package that contains the external packages used by EDA, such as Fluentd and Cert Manager.
- `eda-kpt-base` - the core package that contains the Nokia EDA components, such as the Config Engine, the necessary secrets and configmaps.
- `eda-kpt-playground` - the package that contains the Nokia EDA resources that bootstrap your Nokia EDA cluster with the node profiles, allocation pools and node users.

Each package has its own set of Kpt setters that you can choose to use to overwrite the default values in the manifests. You will find the complete list of setters and the default values in the block below.

/// details | Kpt setters reference
    type: subtle-note

> Run `make list-kpt-setters-external-packages`, `make list-kpt-setters-core` or `make list-kpt-setters-playground` to see the list of setters for the respective package in your terminal and their current values.

//// tab | eda-external-packages

--8<-- "docs/software-install/deploying-eda/setters-reference/eda-external-packages.md"

////
//// tab | eda-kpt-base

--8<-- "docs/software-install/deploying-eda/setters-reference/eda-kpt-base.md"

////

//// tab | eda-kpt-playground

--8<-- "docs/software-install/deploying-eda/setters-reference/eda-kpt-playground.md"

////
///

If you need to customize the installation besides the parameters provided in the `prefs.mk` file, you should create the YAML file with the Kpt setters key/value pairs that follows the Kpt setters format like this:

```yaml title="<code>my-setters.yml</code>"
apiVersion: v1
kind: ConfigMap #(1)!
metadata:
  name: my-setters
data:
  GOGS_REPLICA_PV_CLAIM_SIZE: 10Gi #(2)!
  # add more setters if required
```

1. The setters file resembles a K8s ConfigMap resource, but it is not applied to your cluster, it is only used by the kpt tool to read the values from it.
2. The setter's key must match the name of the setter variable in the manifest file.

Now that you have your setters file with the necessary values, you should set the path to it in the preferences file:

```makefile
KPT_SETTERS_FILE := my-setters.yml
```

And that's it! The kpt will read the values from the setters file and apply them to the manifests when you run the installation commands.

### Credentials and secrets

Nokia EDA platform uses a set of credentials to authenticate and authorize access to various components. These credentials are set to their respective default values and can be modified pre and post installation. The tables below lists the components, the associated credentials and the matching [Kpt setters](#kpt-setters) that an admin can use to customize them at the installation time.

#### Git

| Component | Default value | Kpt Setter {: .nowrap} | Notes
| ----------- | ------------ | ------------ | -- |
| Internal Git server (Gogs) admin username | `eda` | `GOGS_ADMIN_USER` | Sets the username for the internal Git server. Not applicable if an external Git server is used. <small>Base64 encoded</small> |
| Internal Git server (Gogs) admin password | `eda` | `GOGS_ADMIN_PASS` | Same note as for the admin username. <small>Base64 encoded</small> |
| Config Engine Git username | `eda` | `CE_GIT_USERNAME` | Should match the Git server admin username. <small>Base64 encoded</small> |
| Config Engine Git password | `eda` | `CE_GIT_PASSWORD` | Should match the Git server admin password. <small>Base64 encoded</small> |

In case the value of `GOGS_ADMIN_USER`/`CE_GIT_USERNAME` was changed, make sure to set the setters for the repository paths as per the table below. The path values are provided as raw text values.

| Component | Default value | Kpt Setter | Notes
| ----------- | ------------ | ------------ | -- |
| Custom resources repo | `/eda/customresources.git` | `GIT_REPO_CHECKPOINT` | |
| Apps repo | `/eda/apps.git` | `GIT_REPO_APPS` | |
| User settings repo | `/eda/usersettings.git` | `GIT_REPO_USER_SETTINGS` | |
| Credentials repo | `/eda/credentials.git` | `GIT_REPO_SECURITY` | |
| Identity repo | `/eda/identity.git` | `GIT_REPO_IDENTITY` | |

#### Nokia EDA user

Nokia EDA users are managed by the Keycloak identity provider. During installation, an admin user is created with a temporary default password. It is possible to change the default admin user password[^1] and disable the temporary flag[^2].

| Component | Default value | Kpt Setter | Notes
| ----------- | ------------ | ------------ | -- |
| Nokia EDA admin password | `admin` | `SECRET_EDA_ADMIN_PASSWORD` | <small>Base64 encoded</small> |
| Set password as temporary | `true` | `RESET_EDA_ADMIN_PASSWORD_ON_FIRST_LOGIN` | <small>Boolean</small> |

#### Keycloak

The Keycloak identity provider is managed by its own admin user and its credentials can be customized using the following setters:

| Component | Default value | Kpt Setter | Notes
| ----------- | ------------ | ------------ | -- |
| Keycloak admin username | `admin` | `SECRET_KC_ADMIN_USERNAME` | <small>Base64 encoded</small> |
| Keycloak admin password | `admin` | `SECRET_KC_ADMIN_PASSWORD` | <small>Base64 encoded</small> |

#### Postgres DB

Lastly, there is a postgres database used by the Keycloak. The database password can also be customized:

| Component | Default value | Kpt Setter | Notes
|-----------|------------|------------| -- |
| Postgres DB password  | `password` | `SECRET_PG_DB_PASSWORD` | <small>Base64 encoded</small> |

## Installing Nokia EDA

When the necessary parameters are set, follow these steps to install Nokia EDA.

//// html | div.steps

1. Set the desired EDA version. <small>(optional)</small>

    To install a specific version of Nokia EDA instead of the latest version, set the `EDA_CORE_VERSION` and `EDA_APPS_VERSION` variables in the [preferences file](#preferences-file). For example, to choose the -{{eda_version}}- version of EDA, add the following lines to the `prefs.mk` file:

    ```text
    EDA_CORE_VERSION=-{{eda_version}}-
    EDA_APPS_VERSION=-{{eda_version}}-
    ```

    In the current release, both variables must be set to the same version.

2. Download Nokia EDA packages.

    ```bash
    make download-tools download-pkgs
    ```

3. Set up the [MetalLB](https://metallb.io/) environment for VIP management.

    ```bash
    make metallb
    ```

4. Install the necessary external packages.

    ```bash
    make install-external-packages
    ```

    /// admonition | Note
        type: subtle-note
    If this command exits with an error, wait 30 seconds and try again. Sometimes Kubernetes is a bit slower in reconciling the change than the command waits for.
    ///

5. Change the eda-git Kubernetes service to a ClusterIP service instead of a LoadBalancer type.

    ```bash
    kubectl -n eda-system patch service eda-git -p '{"spec": {"type": "ClusterIP"}}'
    ```

6. Generate the Nokia EDA core configuration.

    ```bash
    make eda-configure-core
    ```

7. Install Nokia EDA core components.

    ```bash
    make eda-install-core
    ```

    /// admonition | Note
        type: subtle-note
    If the command hangs for a long time (>5 minutes) on "reconcile pending" for a workflow definition, cancel the command and try again; KPT is designed to handle these cases. This can happen occasionally depending on the Kubernetes cluster.
    ///

8. Verify that the Config Engine is up and running.

    ```bash
    make eda-is-core-ready
    ```

9. Install all the standard Nokia EDA apps.

    This step can take approximate 5 to 15 minutes, depending on your connectivity.

    ```bash
    make eda-install-apps
    ```

10. Bootstrap Nokia EDA.

    Bootstrapping will create base resources into the Nokia EDA cluster, such as IP pools.

    ```bash
    make eda-bootstrap
    ```

11. Configure two-networks deployment.

    If your deployment uses two networks, create a second VIP pool for the OAM VIP address.

    ```bash
    make metallb-configure-pools METALLB_VIP=<OAM VIP> LB_POOL_NAME=pool-nb
    ```

    And create the OAM UI/API service using the new VIP pool.

    ```bash
    make eda-create-api-lb-svc API_LB_POOL_NAME=pool-nb
    ```

12. Optional: Deploy an example topology.

    If you configured Nokia EDA to manage the simulated network (Digital Sandbox), you can load an example topology that will be instantiated as virtual simulators in the same Nokia EDA cluster by running:

    ```bash
    make topology-load
    ```

////

## Accessing the Nokia EDA deployment

You can now access the new Nokia EDA deployment using the following methods:

- use `https://OAM-VIP` if Virtual IP (VIP) was provided as `EXT_DOMAIN_NAME` in the preferences file used during the installation.
- if an FQDN is configured for the `EXT_DOMAIN_NAME` field, use `https://FQDN`

Both examples assume that `EXT_HTTPS_PORT` was set to `443` in the preferences file.

[^1]: Note, that it is not possible to change the default admin username.
[^2]: API clients will receive an "Account is not fully set up” error if attempting to authenticate using a temporary password
