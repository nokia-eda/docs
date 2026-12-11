# Preparing for installation

## Download the Nokia EDA installation playground

Ensure that your Linux installation[^1] environment meets the requirements described in [Installation platform requirements](index.md#installation-platform-requirements).

Clone the playground repository to your tools-system.

```bash
git clone https://github.com/nokia-eda/playground && cd playground 
```

### Installing tools

Download the CLI tools that the installation process relies on.

```bash
make download-tools
```

As a result of this command, the `kind`, `edactl`, `kubectl`, `k9s`, `kpt`, `helm` and `yq` utilities will be installed in the `./tools` directory.

### Obtaining the Nokia EDA packages

Nokia EDA is packaged using the [Kubernetes Package Tool](https://kpt.dev) (kpt). Nokia EDA uses this package manager tool to install core Nokia EDA components. The installer downloads two kpt packages by downloading their relevant git repositories.

To obtain the Nokia EDA package, enter the following command:

```
make download-pkgs
```

This command downloads the following git repositories to their respective directories:

* Nokia EDA kpt package in the `eda-kpt` directory
* Nokia EDA built-in catalog in the `catalog` directory

## Download edaadm tools

Ensure that your Linux installation environment meets the requirements described in [Installation platform requirements](index.md#installation-platform-requirements).

Clone the EDAADM repository:

```bash
git clone https://github.com/nokia-eda/edaadm && cd edaadm
```

The CLI tool that orchestrates the configuration and installation of the Nokia EDA platform in a production environment is called `edaadm`. To download `edaadm` and the tools it relies on, run the following commands from the root of the `edaadm` repository:

```bash
make -C bundles/ download-tools
```

This step downloads[^2] the `edaadm` CLI tool for your architecture in the `./bundles/tools` directory. You can copy the `edaadm` binary from the `./bundles/tools` directory to a location in your `$PATH` to make it available in your shell for future use, for example:

```bash title="copying edaadm to /usr/local/bin"
sudo cp bundles/tools/edaadm* /usr/local/bin/edaadm
```

/// note | Upgrading <code>edaadm</code> tool
Running the latest version of the `edaadm` tool is recommended. To upgrade the `edaadm` tool, perform `git pull` in the `edaadm` repository to update the local repository to the latest version and execute the `make -C bundles/ download-tools` command to download the latest available `edaadm` binary.

This will download the latest `edaadm-<version>` binary to the `./bundles/tools` directory.  Copy it to the `/usr/local/bin` directory to replace the older version of the `edaadm` binary:

```bash title="copying edaadm to /usr/local/bin"
sudo cp bundles/tools/edaadm* /usr/local/bin/edaadm

```

///

## Download the VM Talos boot media

The Talos boot media is what the VMs boot from. It has the Talos version that the `edaadm` release deploys; see the [Talos Kubernetes version table](index.md#talos-kubernetes).

Run `edaadm boot-media prepare` with the `--platform` flag that matches the environment in which you deploy the VMs. For an air-gapped installation, add the `--is-airgap` flag. That flag also builds the Assets VM boot media, so the media can be transferred with the other assets.

/// admonition | Platform must match the edaadm configuration file
    type: subtle-note
The `--platform` value of `edaadm boot-media prepare` and the [`platform`](deploying-eda/setting-up-the-eda-virtual-machine-nodes.md#edaadm-configuration-file-fields) field of the edaadm configuration file must refer to the same platform.
///

### Downloading the KVM image

/// tab | Internet-connected

```bash
edaadm boot-media prepare --platform nocloud
```

The command saves the boot media to the `boot-media/compute-node` directory, relative to the directory where you run the command. Boot the VMs from the `nocloud-amd64.iso` file.

///

/// tab | Air-gapped

```bash
edaadm boot-media prepare --platform nocloud --is-airgap
```

The command saves the Nokia EDA node boot media to `boot-media/compute-node/` and the Assets VM boot media to `boot-media/asset-host/asset-host-nocloud-amd64.iso`. Run the command from the root of the `edaadm` repository, with Docker running, so the boot media is included in the archive you transfer. [Preparing the boot media](air-gapped/downloading-the-assets.md#preparing-the-boot-media) covers this command in more detail.

///

### Downloading the VMware OVA image

/// tab | Internet-connected

```bash
edaadm boot-media prepare --platform vmware
```

The command saves the boot media to the `boot-media/compute-node` directory, relative to the directory where you run the command. Boot the VMs from the `vmware-amd64.ova` file.

///

/// tab | Air-gapped

> This command requires Linux kernel version 6 or higher when it embeds the Assets VM image cache.

```bash
edaadm boot-media prepare --platform vmware --is-airgap
```

The command saves the Nokia EDA node boot media to `boot-media/compute-node/` and the Assets VM boot media to `boot-media/asset-host/asset-host-vmware-amd64.ova`. Run the command from the root of the `edaadm` repository, with Docker running, so the boot media is included in the archive you transfer. [Preparing the boot media](air-gapped/downloading-the-assets.md#preparing-the-boot-media) covers this command in more detail.

///

[^1]: This system might also be referred to as the "tools-system" further in this documentation.
[^2]: The `edaadm` binaries for different platforms can be found at https://github.com/nokia-eda/edaadm/releases/.
