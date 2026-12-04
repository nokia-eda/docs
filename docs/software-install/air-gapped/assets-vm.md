# Assets VM

-{{ js_script("/javascripts/viewer-static.min.js") }}-

If you chose to use the EDA Assets VM for all or some of the hosting services required to host the downloaded assets in the air-gapped environment, you need to deploy and configure the Assets VM in the air-gapped environment.

The Assets VM runs the container registry, Git server, and web server that host the downloaded assets in the air-gapped environment.

> A single Assets VM can be used for multiple deployments and versions of EDA, as the assets for multiple versions of EDA can be uploaded to the same Assets VM.

## Prerequisites

<!-- --8<-- [start:prerequisites] -->

The downloaded assets are [transferred](downloading-the-assets.md#transferring-the-assets-to-the-air-gapped-environment) to the air-gapped environment.

### Loading the Kpt Setters image

/// admonition | Note
    type: subtle-note
These steps are to be executed in the air-gapped environment.
///

The Assets VM services are installed with `edaadm shipyard`, which includes the Assets VM packages and does not need any additional tools or container images.

The Nokia EDA installation playground, which you use to [install Nokia EDA](../deploying-eda/installing-the-eda-application.md), uses [Kpt](https://kpt.dev) - a package manager for Kubernetes. Kpt relies on the `kpt-apply-setters` container to be present in the local Docker image cache of the system that runs the playground. The container image is part of the `eda-bundle-tools` bundle. If you downloaded the default bundle list, which includes `eda-bundle-tools`, you will have that bundle on your air-gapped system. If you do not have it yet, download the default bundle list on a system with Internet access using `make -C bundles/ save-default-bundles`.

To load the `kpt-apply-setters` image from the `eda-bundle-tools` bundle, follow these steps:

/// html | div.steps

1. Ensure you have changed into the directory of the [cloned `edaadm` repository](../preparing-for-installation.md#download-edaadm-tools).

    ```bash title="changing into edaadm repository directory"
    cd path/to/edaadm
    ```

2. Import the image into the local Docker image cache.

    The bundle and `kpt-apply-setters` versions may change in future releases. In that case, replace `3-0-0` and `0-1-1` with the appropriate versions.

    ```bash
    docker load -i ./bundles/eda-cargo/eda-bundle-tools-3-0-0/images/srl-labs-kpt-apply-setters-0-1-1
    ```

///

<!-- --8<-- [end:prerequisites] -->

## Deploying the VM

/// admonition | Caution
    type: note
These steps are meant to be executed in the air-gapped environment.
///

The procedure for deploying the Assets VM is similar to deploying the Nokia EDA Talos Kubernetes cluster nodes and uses the `edaadm` CLI to manage the deployment process.

### Preparing the Assets VM EDAADM Configuration File

The EDAADM configuration file declaratively defines the machine/VM configuration and the Kubernetes cluster parameters and is an abstraction on top of the [Talos machine config](https://docs.siderolabs.com/talos/v1.11/reference/configuration/overview). You will find the edaadm configuration for the Assets VM very similar to the config file used for [Nokia EDA Kubernetes nodes](../deploying-eda/setting-up-the-eda-virtual-machine-nodes.md#preparing-the-edaadm-configuration-file) with a few minor differences:

* It is a config file for a single machine.
* The `clusterName` must be unique and different from the Nokia EDA Kubernetes cluster.
* The top-level `platform` field must be set to the platform of the Assets VM boot media: `nocloud` for KVM or `vmware` for VMware vSphere.
* The following additional fields must be present in the machine definition of the Assets VM:

    ```yaml
    enableImageCache: true
    localPathProvisioner: "/var/mnt/local-path-provisioner"
    ```

/// admonition | Notes
    type: subtle-note

1. Consult the full list of edaadm configuration file options to customize your Assets VM configuration: **[EDAADM Configuration file fields](../deploying-eda/setting-up-the-eda-virtual-machine-nodes.md#edaadm-configuration-file-fields)**.
2. The Assets VM needs only one network interface, preferably on the planned OAM network for the Nokia EDA Kubernetes cluster. It must be reachable from that OAM network during EDA installation.
3. The Assets VM uses local path provisioner for storage and does not need a storage disk (`disks.storage`). Define the OS disk only. [^1]
4. Leave `k8s.version` unset. The Assets VM runs the latest Kubernetes version that `edaadm` ships.[^3]
///

Consider an example edaadm configuration for an Assets VM that you can use as a reference when creating your own configuration file:

```yaml title="Example edaadm configuration for the Assets VM - <code>eda-assets-deployment.yaml</code>"
version: -{{ eda_version }}- #(1)!
clusterName: eda-airgap-assets #(2)!
platform: nocloud #(3)!
machines:
    - name: eda-assets
      endpoint: 192.0.2.228
      enableImageCache: true
      localPathProvisioner: "/var/mnt/local-path-provisioner"
      interfaces:
        - name: eth0
          dhcp: false
          interface: eth0
          addresses:
            - 192.0.2.228/23
          routes:
            - network: 0.0.0.0/0
              gateway: 192.0.2.1
          mtu: 9000 #(5)!
      disks:
        os: /dev/vda #(4)!
k8s:
    stack: ipv4
    primaryNode: eda-assets
    endpointUrl: https://192.0.2.228:6443
    allowSchedulingOnControlPlanes: true
    control-plane:
        - eda-assets
    time:
        disabled: false
        servers:
            - 192.0.2.253
            - 192.0.2.254
    nameservers:
        servers:
            - 192.0.2.254
            - 192.0.2.253
```

1. Nokia EDA version string. Not relevant for the Assets VM, but required by edaadm.
2. The Kubernetes cluster name for the Assets VM must be unique and different from the names specified for the Nokia EDA Kubernetes cluster.
3. The Talos platform of the Assets VM: `nocloud` for KVM or `vmware` for VMware vSphere. It must match the platform used with `edaadm boot-media prepare`.
4. Only the OS disk is defined. The Assets VM does not need a storage disk.
5. Pay attention to the configured MTU, as the Linux bridges, interfaces, and networks between the Assets VM and the Nokia EDA Kubernetes cluster nodes must support the same MTU.

Assuming you are in the `edaadm` repository root, save the configuration file as `eda-assets-deployment.yaml`.

### Generating the Talos machine configuration files

After creating the Assets VM EDAADM configuration file, the next step is to generate all the configuration files that are necessary to deploy the Kubernetes environment for the Assets VM.

Use the `edaadm` tool to generate the Talos configuration out of the EDAADM configuration file:

```bash
edaadm generate -c eda-assets-deployment.yaml
```

The output should look similar to the following (a portion has been removed):

```
 →  ConfigFile is eda-assets-deployment.yaml
...
 •  [1/9] Validating Platform
 ✓  [1/9] Validated Platform
 •  [2/9] Validating Machines
 ✓  [2/9] Validated Machines
 •  [3/9] Validating Machine K8s roles
 ✓  [3/9] Validated Machine K8s roles
 •  [4/9] Validating Primary Node
 ✓  [4/9] Validated Primary Node
 •  [5/9] Validating Endpoint URL
 ✓  [5/9] Validated Endpoint URL
 •  [6/9] Validating K8S Version
 ✓  [6/9] Validated K8S Version
 •  [7/9] Validating Stack
 ✓  [7/9] Validated Stack
 •  [8/9] Validating Virtual IP
 ✓  [8/9] Validated Virtual IP
 •  [9/9] Validating Storage
 ✓  [9/9] Validated Storage
 ✓  Spec is validated
 ↳  Generating secrets for eda-airgap-assets
 →  Created eda-airgap-assets/secrets.yaml
generating PKI and tokens
 →  Created eda-airgap-assets/eda-assets.yaml
 →  Created eda-airgap-assets/talosconfig.yaml
```

The generated Talos configuration files will be available in the `eda-airgap-assets` folder which is named after the `clusterName` specified in the EDAADM configuration file.  
The machine config file for the Assets VM is named `eda-assets.yaml` after the `name` field specified in the `machines` section of the EDAADM configuration file.

### Creating the Assets VM on KVM

/// admonition | Caution
    type: note
This procedure is executed on the KVM Hypervisor which will host the Assets VM.
///

/// html | div.steps

1. Ensure that the `virt-install` tool is installed on the KVM hypervisor.

    If you need to install the tools, use the following command:

    ```bash
    sudo yum install virt-install
    ```

    or

    ```bash
    sudo apt --no-install-recommends install virtinst
    ```

2. Verify that the Assets VM ISO image is available.

    The Assets VM ISO image was generated in the [Preparing the boot media](downloading-the-assets.md#preparing-the-boot-media) procedure (KVM tab) and should be available in the air-gapped environment after you [transfer the assets](downloading-the-assets.md#transferring-the-assets-to-the-air-gapped-environment) from the public environment.

    ```bash title="executing the <code>ls</code> command from the edaadm repository root"
    ls -lh ./boot-media/asset-host/asset-host-nocloud-amd64.iso
    ```

    <div class="embed-result">
    ```{.text .no-select .no-copy}
    -rw-r--r-- 1 root root 684M Nov 12 18:10 boot-media/asset-host/asset-host-nocloud-amd64.iso
    ```
    </div>

3. Prepare Assets VM cloud-init files.

    The next step is to create the cloud-init ISO file with the machine configuration file and the necessary metadata.

    Use the `edaadm` tool to generate the cloud-init files for the Assets VM using the edaadm configuration file:

    ```bash
    edaadm make-iso -c eda-assets-deployment.yaml
    ```

    The `eda-assets-data.iso`[^2] file will be created in the `eda-airgap-assets` folder containing the cloud-init information for the Assets VM:

    * `meta-data` file containing the instance-id and local-hostname values set to `.machines[*].name`
    * `network-config` file containing `version: 2` key/value pair. Device types are not specified and will be defined by Talos.
    * `user-data` file containing the Talos machine configuration file for the Assets VM.

4. Create the virtual machine.
    This step uses both the cloud-init ISO created by `edaadm make-iso` (`eda-assets-data.iso`) and the Assets VM boot ISO generated by `edaadm boot-media prepare` (`asset-host-nocloud-amd64.iso`).

    ```bash
    virt-install -n eda-assets \
    --description "EDA Assets VM for EDA" \
    --noautoconsole --os-variant=generic \ #(1)!
    --memory 16384 --vcpus 4 --cpu host \
    --disk eda-assets-rootdisk.qcow2,format=qcow2,bus=virtio,size=300 \
    --cdrom ./boot-media/asset-host/asset-host-nocloud-amd64.iso \
    --disk eda-assets-data.iso,device=cdrom \
    --network bridge=br0,model=virtio
    ```

    1. Depending on the `virt-install` version, the `--os-variant=generic` option might not be supported. In that case use `--os-type=generic` instead.

    //// warning
    Pay attention to the MTU value. The Linux bridges, interfaces, and networks between the Assets VM and the Nokia EDA Kubernetes cluster nodes must all allow for the same MTU size.
    ////

///

### Creating the Assets VM on VMware vSphere

/// admonition | Caution
    type: note
This procedure is executed in the air-gapped environment for a VMware vSphere deployment.
///

/// html | div.steps

1. Ensure that the `ovftool` is installed.

    To deploy the Assets VM OVA image on VMware vSphere, the `ovftool` must be installed on the system from which you will create the deployment.

2. Deploy Assets VM OVA image.

    From the root of the `edaadm` repository, create a base64-encoded string from the Talos machine configuration for the Assets VM. If you used the example configuration file above, run:

    ```bash
    export NODECONFIG=$(base64 -i eda-airgap-assets/eda-assets.yaml)
    ```

    Deploy the Assets VM OVA image generated in the [Preparing the boot media](downloading-the-assets.md#preparing-the-boot-media) procedure (VMware vSphere tab) using the `ovftool` command:

    ```bash
    ovftool --acceptAllEulas --noSSLVerify \
    -dm=thin \
    -ds=DATASTORE \
    -n=eda-assets \
    --net:"VM Network=OAM" \
    --prop:talos.config="${NODECONFIG}" \
    ./boot-media/asset-host/asset-host-vmware-amd64.ova \
    vi://admin%40vsphere.local@vcenter.tld/My-DC/host/Cluster/Resources/My-Resource-Group
    ```

3. Adjust the Assets VM resources.

    After deploying the VM using the OVA image:

    * Increase the number of vCPUs to 4.
    * Increase the memory to 16G.
    * Increase the main disk size to 300G. On boot, Talos automatically extends the file system.
    * Enable 100% resource reservation for the CPU, memory and disk.
///

## Bootstrap the Assets VM

The Assets VM runs Talos Kubernetes and needs to be bootstrapped using the `edaadm` tool. Use the edaadm configuration file created previously to bootstrap the Assets VM.

```bash
edaadm bootstrap-k8s -c eda-assets-deployment.yaml
```

## Obtaining the Kubernetes config file

Once the Assets VM Kubernetes cluster is bootstrapped, use the `edaadm` command to fetch the Kubernetes configuration file (kubeconfig) for use with `kubectl`.

/// html | div.steps

1. Obtain the Kubernetes configuration file.

    Execute the following command in the folder with the `eda-assets-deployment.yaml` EDAADM configuration file.

    ```bash
    edaadm get-kubeconfig -c eda-assets-deployment.yaml
    ```

2. Configure the Kubernetes configuration file in your environment.

    You can configure your environment to use the `kubeconfig` file with the `kubectl` command.

    ```bash
    export KUBECONFIG=eda-airgap-assets/kubeconfig.yaml
    ```

3. Verify that the Assets VM node is up and running.

    You can use the typical `kubectl` commands.

    ```bash
    kubectl get nodes
    ```

///

When the node is up and ready, continue with deploying the Assets VM services.

## Assets host services

The Assets VM is a single-node Kubernetes cluster used to run the assets host services, such as the container registry, Git server, and web server.
These services are not baked into the Assets VM image, but are deployed as applications on top of the Kubernetes cluster.

-{{ diagram(path='./diagrams/assets-vm-services.drawio', title='Assets host services in Assets VM', page=0, zoom=1.0) }}-

The `edaadm shipyard` command installs the services. The packages that make up the services are embedded in the `edaadm` binary and are applied in the following order:

| Package | Content |
|---------|---------|
| `storage` | The local path provisioner that provides persistent volumes. |
| `gateway` | The Kubernetes Gateway API CRDs, the agentgateway that routes the traffic to the services, and the `Gateway` that listens on ports 80 (HTTP) and 443 (HTTPS) of the Assets VM. HTTPS is terminated with the `eda-assets-tls` certificate that is part of the package. |
| `shipyard` | The `eda-assets` deployment in the `eda-assets` namespace: Caddy as the front end, the Forgejo Git server, the container registry, and the web server for the artifacts. |

The services are available on the Assets VM address at the following paths:

| Path | Service |
|------|---------|
| `/v2` | Container registry. Anonymous pull, authenticated push. |
| `/git` | Git server. |
| `/artifacts-upload/` | Web server upload endpoint. Authenticated. |
| `/artifacts/` | Read-only view of the uploaded artifacts. |
| `/` | Landing page. |

### Customizing the assets host services

The deployed assets host services can be customized by providing custom values (setters) for the services. To write the available setters with their default values to a file, run the following command from the `edaadm` repository:

```bash
edaadm shipyard list-setters --output-config kpt-setters.yaml
```

The command lists the available setters and their current values, and writes them to the `kpt-setters.yaml` file. The `kpt/configs/kpt-setters.yaml` file of the `edaadm` repository is a sample setters file in the same format.

Edit the values in the `kpt-setters.yaml` file. Delete the setters that you do not want to change. The following setters are the ones you are most likely to change:

| Setter | Default value | Description |
|--------|---------------|-------------|
| `B64_ASSET_HOST_GIT_USERNAME`<br>`B64_ASSET_HOST_GIT_PASSWORD` | `eda-admin`<br>`eda-admin` | Base64-encoded credentials of the Git server administrator. The username must differ from the organization name set by `FORGEJO_EDA_ORG_NAME`, because Forgejo users and organizations share one namespace. |
| `B64_ASSET_HOST_ARTIFACTS_HTPASSWORD` | user `eda`, password `eda` | Base64-encoded htpasswd entry for the web server uploads. |
| `B64_ASSET_HOST_REGISTRY_USERNAME`<br>`B64_ASSET_HOST_REGISTRY_PASSWORD_HASH` | user `eda`, password `eda` | Base64-encoded registry username, and the base64-encoded **bcrypt** hash of the registry password. A single registry user is supported. |
| `FORGEJO_EDA_ORG_NAME` | `eda` | The Git organization that contains the EDA repositories. |
| `USER_REPOS_TO_CREATE` | empty | A space-separated list of additional Git repositories to create, for example repositories of [user bundles](asset-bundles.md#custom-repositories). |
| `EDA_ASSETS_REGISTRY_PVC_SIZE`<br>`EDA_ASSETS_ARTIFACTS_PVC_SIZE`<br>`FORGEJO_PV_CLAIM_SIZE` | `100Gi`<br>`100Gi`<br>`24Gi` | The size of the registry, artifacts, and Git server volumes. |
| `REGISTRY` | `ghcr.io/nokia-eda/adm` | The registry prefix of the Assets VM service images. The default matches the image cache embedded in the Assets VM boot media. Change it only if you passed a different `--asset-host-source-registry` to `edaadm boot-media prepare`. |

/// admonition | Git credentials changed in edaadm v5.0.0
    type: warning

The default Git server credentials of the Assets VM are `eda-admin` (username and password) when the Assets VM is deployed with `edaadm` v5.0.0 or later. Earlier `edaadm` releases, and any Assets VM that you booted during a previous installation and did not redeploy, use `eda` (username and password) for the Git server. Use the credentials that your Assets VM is actually running with when you upload the assets and when you configure the EDA installation. For `eda`/`eda`, the base64-encoded value of both the username and the password is `ZWRh`.
///

The following commands generate the values of the credential setters for a given user and password:

```bash title="Generating the credential setter values"
# B64_ASSET_HOST_GIT_USERNAME, B64_ASSET_HOST_GIT_PASSWORD, B64_ASSET_HOST_REGISTRY_USERNAME
echo -n "<value>" | base64

# B64_ASSET_HOST_ARTIFACTS_HTPASSWORD
printf $(htpasswd -nb <user> <password>) | base64

# B64_ASSET_HOST_REGISTRY_PASSWORD_HASH (bcrypt only, md5/apr1 hashes are rejected)
htpasswd -nbB <user> <password> | head -n1 | cut -d: -f2- | tr -d '\n' | base64 -w0
```

/// admonition | Note
    type: subtle-note
The credentials set here are the credentials that you provide when you [upload the assets](uploading-assets.md) and when you configure the Nokia EDA installation to use the Assets VM.
///

### Deploying the assets host services

To deploy the assets host services, run the following command from the root of the `edaadm` repository. The command uses the `KUBECONFIG` environment variable [exported earlier](#obtaining-the-kubernetes-config-file) to access the Assets VM cluster; use the `--kubeconfig` flag to select a different kubeconfig file.

/// tab | Install with defaults

```bash
edaadm shipyard install
```

The services are deployed with the default setter values.

///

/// tab | Install with custom settings

```bash
edaadm shipyard install --configure kpt-setters.yaml
```

The `kpt-setters.yaml` file is the setters file from [Customizing the assets host services](#customizing-the-assets-host-services).

///

The command applies the packages in order, and waits for the gateway and storage pods to be ready. It deploys the shipyard application which is a container registry, git server and a web server on the kubernetes cluster running on the Assets VM. Verify that the pods are running:

```bash
kubectl get pods -n eda-assets
```

/// admonition | Notes
    type: subtle-note

1. Rerunning the `edaadm shipyard install` command updates the existing installation.
2. The registry credentials are passed to the `eda-assets` pod as environment variables. After you change the registry credentials, rerun the `edaadm shipyard install` command and restart the `eda-assets` pod with `kubectl -n eda-assets rollout restart deployment eda-assets`.
3. To remove the services, run `edaadm shipyard uninstall`. If you deployed with `--configure`, pass the same file.
4. An Assets VM that runs the services of an earlier `edaadm` release (v4.1.0 and earlier) cannot be upgraded in place. Create a new Assets VM instead and upload the assets to it.
///

Once the Assets VM is deployed and the hosting services are running, you need to upload the assets to the Assets Host.

[:octicons-arrow-right-24: Upload the assets](uploading-assets.md)

[^1]: The `localPathProvisioner` path creates a Talos user volume that the Assets VM services use for persistent storage. Talos mounts the user volume at `/var/mnt/<last element of the path>`, which is `/var/mnt/local-path-provisioner` for the path above. Use the path shown, because the Assets VM storage package is configured for this mount point. Do not define a storage disk for the Assets VM, otherwise `edaadm` generates a Rook Ceph configuration for it.
[^2]: Where `eda-assets` is the name of the machine defined in the EDAADM configuration file.
[^3]: The image cache embedded in the Assets VM boot media contains the images of the default Kubernetes version of `edaadm`, together with the Assets VM service images, so leave `k8s.version` unset. There is usually no need to change the Kubernetes version. To embed a different version, write the default image list with `edaadm bundle image-list-asset-host --write-bundle-file <file>` and the Kubernetes images for that version with `edaadm bundle image-list-k8s --k8s-version <version> --write-bundle-file <k8s-file>`. Include the images from `<k8s-file>` in `<file>`. The bundle passed to the cache replaces the whole image list, so `<file>` must still contain the Assets VM service images. Pass it to `edaadm boot-media prepare` with `--embed-image-cache-bundle <file>`. The version must be supported by the Talos version of `edaadm` and must not be newer than the default Kubernetes version of `edaadm`. See [Supported Kubernetes versions](../kubernetes-compatibility.md).
