# Downloading the assets

/// admonition | Caution
    type: note
Run these steps in the public environment, which has Internet access.
///

The assets download operation fetches container images, Git repositories, and other artifacts needed to run Nokia EDA and its applications, and stores them on the local machine's disk.

## Downloading the Nokia EDA Assets Bundles

Nokia EDA asset bundles contain the resources needed to run Nokia EDA and its applications. These resources include container images, repositories, tools, and more.

The user is free to choose which bundles to download based on the needs of the air-gapped environment, with the default bundle list being the only mandatory one. The procedure for downloading the bundles is as follows:

/// html | div.steps

1. Ensure you have changed into the directory of the [cloned `edaadm` repository](../preparing-for-installation.md#download-edaadm-tools).

    ```bash title="changing into edaadm repository directory"
    cd path/to/edaadm
    ```

2. Select Nokia EDA version.

    Set the `EDA_CORE_VERSION` and `EDA_APPS_VERSION` environment variables in your shell to the target Nokia EDA release version. Otherwise, the latest version is assumed. This ensures that the assets are downloaded for the correct version of Nokia EDA.

    ```bash
    export EDA_CORE_VERSION=-{{ eda_version }}-
    export EDA_APPS_VERSION=-{{ eda_version }}-
    ```

3. Download the default assets bundle list.  

    The [default assets bundle list](../air-gapped/asset-bundles.md#bundle-lists) contains the core components and applications for Nokia EDA and must be available in the air-gapped environment.

    ```bash
    make -C bundles/ save-default-bundles
    ```

    The command will download the bundles from the default bundle list and store the downloaded assets in the `eda-cargo` folder.

    The default bundle list includes the Talos Kubernetes bundle that matches the selected Nokia EDA version. To list the bundles of the default list, including the Talos Kubernetes bundle, run `make -C bundles/ ls-default-bundles`. If your `edaadm` configuration file pins a different Kubernetes version, see [Selecting a custom Kubernetes version](asset-bundles.md#selecting-a-custom-kubernetes-version).

4. Download optional asset bundles.  

    In case additional application or simulator bundles are needed, they can be downloaded with respective make targets:

    ```bash
    make -C bundles/ save-<bundle-list-or-bundle>
    ```

    Replace `<bundle-list-or-bundle>` with one of the following:

    * any of the available [bundle lists](../air-gapped/asset-bundles.md#bundle-lists)
    * individual bundle names from the `make -C bundles/ ls-all-bundles` output.
    * user bundles from the `make -C bundles/ ls-user-bundles` output.

5. Note the bundle names.

    The bundle names will be used in the upload step to upload the assets to the Assets Host or individual services capable of serving the downloaded assets in the air-gapped environment. Therefore, make sure to note the bundle names you used in the download step.
///

## Preparing the boot media

/// admonition | Note
    type: subtle-note
This is the same `edaadm boot-media prepare --is-airgap` command as the air-gapped tab of [Download the VM Talos boot media](../preparing-for-installation.md#download-the-vm-talos-boot-media). If you already ran it there, the boot media are in the `boot-media` directory and the steps below repeat that procedure.
///

The command downloads the Talos boot media that the VMs boot from and builds the boot media for the Assets VM.

The boot media are created for one Talos platform, selected with the `--platform` flag:

| Platform | Environment |
|----------|-------------|
| `nocloud` | KVM |
| `vmware` | VMware vSphere |

The platform must match the `platform` field of the [`edaadm` configuration files](../deploying-eda/setting-up-the-eda-virtual-machine-nodes.md#edaadm-configuration-file-fields) that you use for the Assets VM and the Nokia EDA nodes.

The command does the following:

* Downloads the base Talos boot media for the Nokia EDA Kubernetes cluster nodes from the Talos image factory.
* When the `--is-airgap` flag is set, creates an OCI image cache with the Talos, Kubernetes, and [Assets VM](assets-vm.md) service images, and embeds the cache in a copy of the Talos boot media. The Assets VM uses this cache to start its Kubernetes cluster and the Assets host services without a container registry.

/// html | div.steps

1. Ensure you are in the root of the `edaadm` repository and that Docker is running.

    The command creates the `boot-media` directory in the current directory. Running the command from the `edaadm` repository root makes the boot media part of the repository archive that you [transfer](#transferring-the-assets-to-the-air-gapped-environment) to the air-gapped environment.

    ```bash title="changing into edaadm repository directory"
    cd path/to/edaadm
    ```

    The command pulls the Talos imager container image and runs it to embed the image cache. To use a different container runtime, set the `--container-runtime` flag.

2. Prepare the boot media.

    Run the command with the platform that matches your environment:

    /// tab | KVM

    ```bash
    edaadm boot-media prepare --platform nocloud --is-airgap
    ```

    ///

    /// tab | VMware vSphere

    > This command requires Linux kernel version 6 or higher[^1]

    ```bash
    edaadm boot-media prepare --platform vmware --is-airgap
    ```

    ///

    The command prints the steps it executes and the path of the boot media when it completes.

3. Verify the boot media.

    The boot media are stored in the `boot-media` directory:

    ```{.text .no-select .no-copy}
    boot-media/
    ├── compute-node/
    │   ├── nocloud-amd64.iso
    │   └── nocloud-amd64.raw.xz
    └── asset-host/
        ├── image-cache/
        └── asset-host-nocloud-amd64.iso
    ```

    * `compute-node/` contains the base Talos boot media for the Nokia EDA Kubernetes cluster nodes.
    * `asset-host/` contains the boot media for the Assets VM with the embedded image cache: `asset-host-nocloud-amd64.iso` for KVM or `asset-host-vmware-amd64.ova` for VMware vSphere.

///

/// admonition | Notes
    type: subtle-note

1. If you do not use the Assets VM and host the assets on your own services, omit the `--is-airgap` flag to only download the base Talos boot media.
2. If the Assets VM and the Nokia EDA nodes run on different platforms, run the command once per platform. Use `--skip-compute-media` for the platform that only hosts the Assets VM.
3. The image cache is built from the images that the `--asset-host-source-registry` flag points to (default `ghcr.io/nokia-eda/adm`). The registry must be reachable from the system that runs the command.
///

## Transferring the assets to the air-gapped environment

The following components need to be transferred to the air-gapped environment:

* The `playground` repository cloned during the ["Preparing for installation"](../preparing-for-installation.md#download-the-nokia-eda-installation-playground) step with the downloaded tools.
* The `edaadm` repository, which includes the downloaded assets and the boot media (the `bundles/eda-cargo` and `boot-media` directories).

The assets can be transferred to the air-gapped environment in several ways:

* By archiving the downloaded assets and transferring the archive to the air-gapped environment using the USB drive, network transfer, cloud storage service, etc.
* By moving the Installer host with the downloaded assets to the air-gapped environment.
* By cloning the Installer host disk image and creating a new VM from the cloned image in the air-gapped environment.

If you transfer the assets using archives, each archive must contain the complete repository, not only the downloaded asset files.

/// html | div.steps

1. Archiving the `edaadm` repository

    The `edaadm` repository archive can be created using the `tar` command executed from the root of the `edaadm` repository:

    ```bash
    tar -cf ../edaadm.tar -C .. edaadm
    ```

    This creates an archive file named `edaadm.tar` in the parent directory of the `edaadm` repository. Transfer the archive to the air-gapped environment using your chosen method.

2. Archiving the `playground` repository  

    The `playground` repository archive can be created using the `tar` command executed from the root of the `playground` repository:

    ```bash
    tar -cf ../playground.tar -C .. playground
    ```

    This creates an archive file named `playground.tar` in the parent directory of the `playground` repository. Transfer the archive to the air-gapped environment using your chosen method.
///

In the air-gapped environment, extract the archive using the `tar` command:

```bash title="extracting the archive in the air-gapped environment"
tar -xf edaadm.tar
```

Downloading the assets only stores them on the local machine's disk. Once the assets are downloaded, the next step is to [choose the hosting model](hosting-assets.md) for the assets in the air-gapped environment.

[:octicons-arrow-right-24: Hosting the assets](hosting-assets.md)

[^1]: See https://github.com/siderolabs/talos/issues/9264#issuecomment-2426756838
