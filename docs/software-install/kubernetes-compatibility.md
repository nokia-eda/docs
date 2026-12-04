# Supported Kubernetes versions

Nokia EDA is deployed as an application on a Kubernetes cluster. Each Nokia EDA release supports a specific range of Kubernetes versions; installing or upgrading Nokia EDA on a Kubernetes version outside of this range is not supported.

Use the tables on this page to verify that the Kubernetes version of your cluster is supported by the Nokia EDA release you plan to install or upgrade to.

## Kubernetes version matrix

The following table lists the supported Kubernetes versions for each Nokia EDA release, along with the default Kubernetes version deployed by the matching [`edaadm`](preparing-for-installation.md#download-edaadm-tools) versions for Talos-based installations:

| EDA release | EDA core version | Minimum Kubernetes version | Maximum Kubernetes version | Default Kubernetes version (`edaadm`) |
| ----------- | ---------------- | -------------------------- | -------------------------- | ------------------------------------- |
| 26.12       | v7.0.0           | 1.34                       | 1.37                       | 1.37.1 (5.0.0)                        |
| 26.8        | v6.0.0           | 1.33                       | 1.37                       | 1.36.2 (4.0.0, 4.1.0)                 |
| 26.4        | v5.0.0           | 1.33                       | 1.35                       | 1.34.1 (3.2.0, 3.3.0)                 |
| 25.12       | v4.0.0           | 1.31                       | 1.35                       | 1.34.1 (3.0.0, 3.1.0)                 |
| 25.8        | v3.0.0           | 1.31                       | 1.35                       | 1.32.0 (2.0.0 to 2.3.0)               |
| 25.4        | v2.0.0           | 1.31                       | 1.35                       | 1.32.0 (2.0.0)                        |
| 24.12       | v2.0.0           | 1.31                       | 1.35                       | 1.31.2 (1.0.0), 1.32.0 (2.0.0)        |

The minimum and maximum Kubernetes versions apply to all maintenance releases of the given EDA release (for example, the 26.4 row applies to 26.4.1, 26.4.2, and so on), unless stated otherwise in the release notes.

## Talos-based installations

When Nokia EDA is deployed on Talos Linux using the `edaadm` tool, the Kubernetes version is set by `edaadm`. Each `edaadm` version deploys a default Talos and Kubernetes version, listed in the [Talos Kubernetes](index.md#talos-kubernetes) version table.

You can deploy a different Kubernetes version by setting the `k8s.version` field in the [`edaadm` configuration file](deploying-eda/setting-up-the-eda-virtual-machine-nodes.md#edaadm-configuration-file-fields). The selected version must be supported by both the Talos version deployed by `edaadm` and the Nokia EDA release you install.

/// admonition | Note
    type: subtle-note
`edaadm` versions do not deploy a Kubernetes version newer than their default Kubernetes version. For example, `edaadm` 4.1.0 deploys Kubernetes versions up to and including 1.36.2, and `edaadm` 5.0.0 deploys Kubernetes versions up to and including 1.37.1.
///

/// admonition | Air-gapped installations
    type: subtle-note
The Kubernetes images for an air-gapped installation come from the Talos Kubernetes asset bundle that you download and upload to the Assets Host. The `edaadm` repository provides these bundles for Kubernetes 1.34.1 and 1.37.1 only. If you set `k8s.version` in the `edaadm` configuration file to a different version, the images for that version are not available on the Assets Host. See [Selecting a custom Kubernetes version](air-gapped/asset-bundles.md#selecting-a-custom-kubernetes-version).
///

## OpenShift installations

When Nokia EDA is deployed on [Red Hat OpenShift](openshift/index.md), the supported Kubernetes version is determined by the supported OpenShift version:

| EDA release | Supported OpenShift versions | Corresponding Kubernetes versions |
| ----------- | ---------------------------- | --------------------------------- |
| 26.12       | 4.20 and later               | 1.33 and later                    |
| 26.8        | 4.20 and later               | 1.33 and later                    |
| 26.4        | 4.20 to 4.22                 | 1.33 to 1.35                      |
| 25.12       | 4.16 and later (alpha)       | 1.29 and later                    |
| 25.8        | 4.16 and later (alpha)       | 1.29 and later                    |
| 25.4        | N/A                          | N/A                               |
| 24.12       | N/A                          | N/A                               |

OpenShift support in Nokia EDA releases 25.8 and 25.12 is alpha. OpenShift is not supported in Nokia EDA releases 25.4 and earlier.

## Upgrade considerations

Nokia EDA does not require upgrading Talos or Kubernetes for every Nokia EDA upgrade, unless explicitly stated in the release notes. Before upgrading, verify that the Kubernetes version of your cluster is supported by the target Nokia EDA release. If your cluster runs a Kubernetes version older than the minimum version supported by the target release, upgrade Kubernetes to a version supported by both your current and the target Nokia EDA release before upgrading Nokia EDA.

Nokia EDA releases 26.4.x and below do not support Kubernetes versions newer than 1.35. If you plan to move to a Kubernetes version newer than 1.35, follow the steps described in [Version 26.4.x and below and Kubernetes version compatibility](upgrades/index.md#version-26.4.x-and-below).
