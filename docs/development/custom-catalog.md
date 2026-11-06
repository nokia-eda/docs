# Add a Custom EDA Store Catalog

## Overview

An App Catalog is a structured git repository that contains all the necessary information EDA Store needs to install an
app. The `Manifest`  is the most important one. But the app can also contain other app metadata information for the UI,
like a README, or a license (see the manifest `appInfo`  specification field). The catalog of built-in apps that is
delivered along with EDA can be found here.

## Catalog Structure

The structure of a catalog branch is as follows:

```
apps/
    <app-id>/
        manifest.yaml
        sigstore.json # Optional signature bundle.
        README.md
        LICENSE
        ... # Other useful files, which can be referenced in the manifest and used in the UI.
    <app-id>/
        ...
versions/
    <app-id>/
        0000.jsonl # Version index of the app.
    ...
```

The `<app-id>` is the app group from the manifest `spec.group` field in lowercase, for example `banners.eda.local`.

/// admonition | The manifest of an App must be called `manifest.yaml` and be placed in `apps/<app-id>/manifest.yaml` in the git repository.
    type: note
///

### App Versioning

The EDA Store reads the app versions from the version index files in `versions/<app-id>/`. Each line in an index file is
a JSON record for one app version:

```json
{"version":"v2.1.0","tree":"3f1c9a0e...","published":"2026-10-15T14:00:00Z","signed":"2026-10-15T14:00:00Z"}
{"version":"v2.0.0","deleted":"2026-10-20T09:00:00Z"}
```

| Field       | Description                                                                                                    |
|-------------|----------------------------------------------------------------------------------------------------------------|
| `version`   | The app version.                                                                                               |
| `tree`      | The git tree hash of `apps/<app-id>/` for this version. A commit with this tree must be in the branch history. |
| `published` | The publish time in RFC 3339 format.                                                                           |
| `signed`    | Optional. The signing time, when the version has a signed bundle.                                              |
| `deleted`   | Marks the version as deleted. The EDA Store removes the version from the list.                                 |

A later record for the same version replaces the earlier record. The index files are shards with four-digit names:
`0000.jsonl`, `0001.jsonl`, and so on. The EDA Store reads the shards in number order.

The version field should conform to [Semantic Versioning 2.0](https://semver.org/), prefixed with a "v". For example:
v0.1, v0.1.0-alpha.

Use [`edabuilder publish`](apps/build-publish.md#publishing-an-app) to add an app version. The command commits the app
files and the index record in one commit. The EDA Store ignores git tags for app versions. Republish catalogs that use
tags with `edabuilder publish`.

## Adding a Catalog to the EDA Store

### Creating a Credentials Secret

If the Catalog-hosting Git repository requires authentication, you must create a Kubernetes secret that contains the
credentials to connect to the Catalog git repository over HTTPS. This can be done using the following resource where you
replace the data with the correct `base64` encoded values.

<!-- --8<-- [start:secret-label-caution] -->
/// caution | mandatory label
The secrets used by the app catalog or app registry must have the `eda.nokia.com/backup: "true"` label for the EDA Store
to pick them up.
///
<!-- --8<-- [end:secret-label-caution] -->

/// tab | YAML Resource

```yaml
--8<-- "docs/development/resources/authSecretRef.yaml"
```

///
/// tab | `kubectl apply` command

```bash
kubectl apply -f - <<EOF
--8<-- "docs/development/resources/authSecretRef.yaml"
EOF
```

///

### Creating the Catalog

You can create your own Catalog using the following resource. This uses the above created secret as `authSecretRef`.

/// tab | YAML Resource

```yaml
--8<-- "docs/development/resources/catalog.yaml"
```

///
/// tab | `kubectl apply` command

```bash
kubectl apply -f - <<EOF
--8<-- "docs/development/resources/catalog.yaml"
EOF
```

///

### Selecting Catalog Branches <span id="catalog-branches"></span>

By default, the EDA Store reads the remote default branch of the catalog. When that branch has no version index files,
the EDA Store uses `main` or `master` instead.

To read other branches, list them in the `spec.branches` field:

```yaml
apiVersion: appstore.eda.nokia.com/v1
kind: Catalog
metadata:
  name: your-catalog
  namespace: eda-system
spec:
  title: Your Awesome Catalog
  remoteURL: https://<your-catalog>.git
  authSecretRef: your-creds
  branches:
    - main
    - release-26.12
```

- Each branch must have a valid git branch name and exist on the remote. Otherwise, the EDA Store raises an alarm for
  the catalog.
- The EDA Store shows the app versions of all listed branches together. When the same version is on more than one
  branch, the record with the latest publish time is used.
- To publish to a branch, add `--git-branch <branch>` to `edabuilder publish`.
