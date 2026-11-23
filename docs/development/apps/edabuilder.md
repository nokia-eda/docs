# EDABuilder

`edabuilder` is a standalone CLI tool for performing EDA Store operations such as building and publishing EDA apps or scaffolding the boilerplate code for new apps. The download instructions are mentioned in [Environment setup](setup-env.md) page.

`edabuilder` has the following capabilities:

* `init`: initialize a directory as a project that will hold multiple apps.
* `create app`: scaffold the boilerplate for a new application.
* `create resource`: create a new API resource. These resources are the inputs and outputs of your app, i.e. the main way to interact with your app.
* `create intent`: scaffold boilerplate code for a new config/state intent for one of your API resources.
* `create version`: create a new API version.
* `create dbschema`: define the schema of an EDB table that your state scripts write to.
* `create clienttable`: define a client table and the keys that identify its entries.
* `create clientprovider`: define the fields your app contributes to a client table.
* `build-push`: package an app and host it in a registry[^1].
* `publish`: publish your app to a catalog[^1].
* `release`: build, push and publish your app in one go[^1].
* `sign generate-key-pair`: generate a key pair to sign your app images with[^1].
* `sign app`: sign published app versions in a [target](#configuring-targets)[^1].
* `copy app`: copy published app versions from one [target](#configuring-targets) to another[^1].
* `generate`: based on your API resources, defined in the Go files under `api/`, generate equivalent python models to be used as an SDK in your intents, CRDs, OpenAPI specs, and keep your manifest up-to-date. It also generates your [table schemas](#defining-table-schemas) from the Go files under `tableschemas/`.
* `generate appsettings`: Scaffold a new `settings` directory, which you can further customise to provide documentation for your app's settings.
* `generate appsettings-openapi`: Generate an OpenAPI spec based on the settings struct in your `settings` directory.
* `docs serve`: preview your apps' [documentation](#building-app-documentation) on a local web server.
* `docs build`: build your apps' [documentation](#building-app-documentation) as an HTML site.
* `deploy`: build, publish and install your application in your EDA cluster, allowing you to test it immediately and iteratively, during development[^1].
* `import pyapi`: import a Python API of an existing app into your app.[^2]

/// admonition | Working directories
    type: note
`edabuilder` runs using the current working directory as context. You should run project-related commands from the root of your project (`edabuilder init` for example), and application-related commands from the root of your applications (`edabuilder create resource` for example). Application-related commands can also run from the project root if you point them to the application directory with `--app <app-directory>`.
///

## Initializing a project

When you run `edabuilder init [<project-name>]`, edabuilder initializes either the current directory or a new directory named `project-name` for app development. It populates several directories (`common/`, `core/`, `test/`, `utils/`) with shared libraries and the Python API for EDA core resources that you import in your app scripts, initializes a Git repository, and creates a `PROJECT` file that keeps track of some `project-wide` configuration such your app's publishing authority, production registry and catalog. You can set all of these values with command-line flags. To see the available options, run `edabuilder init -h`.

## Creating an app

From the root directory, run `edabuilder create app --name <app-name>` to create a new directory containing a scaffolded structure for an app. The subdirectories have self-explanatory, categorized names that suggest where to put app files. Additionally, a `manifest.yaml` file is created. The `edabuilder` tool maintains parts of this manifest along the way; see other sections for details.

## Creating a resource

As stated earlier, resources are the main way to interact with your app. Run `edabuilder create resource --name MyCoolKind` to scaffold a barebones resource. The "API definition" is split over two Go files:

* `api/<apiversion>/mycoolkind_api_types.go` holds the spec and status of the resource. This is the file you edit.
* `api/<apiversion>/mycoolkind_base_types.go` holds the resource type itself, its list type and a `KMyCoolKindGVK` variable with the resource's group, version and kind.

From these files, the equivalent Python models are generated at `api/<apiversion>/pysrc/mycoolkind.py`, as well as a CRD under `crds/`, and the OpenAPI spec under `openapiv3/`. Your manifest is automatically kept up-to-date with this change, meaning this new `pysrc` and the CRD are ready to be packaged in your app already.

Every field of a resource that is shown in the UI needs a title, the label of the field in the UI form. Add it with the `+eda:ui:title` annotation in the comment above the field:

```go
type MyCoolKindSpec struct {
	// +eda:ui:title="Login banner"
	// The banner displayed before a user logs in.
	LoginBanner string `json:"loginBanner,omitempty"`
}
```

This applies to the fields in the spec and the status, including the fields of nested structs. If a field has no title, `edabuilder generate` (and every command that runs it, such as `deploy`) fails and lists each field without one:

```text
my-app.eda.local/v1alpha1 MyCoolKind: spec.loginBanner must have a title specified
```

A resource is shown in the UI when its CRD entry in the manifest has a `ui` section with a name and a category, which is the default. Resources created with `--suppress-ui`, typically state resources, don't need titles.

## Creating an intent

In and of itself, a resource consisting of only a CRD is not very useful. You likely intend to trigger some code when an instance of your resource is created, updated, or deleted. We call the scripts containing the code for these trigger events "intents".

Two types of intents exist: _config intents_ and _state intents_. The config intent is really meant for direct interaction: A user creates a resource with some desired parameters, and the intent code is subsequently triggered, performing some action in the cluster. A resource bundled with a config intent is called a "config resource".

In most cases, the state intent is more of a watcher. For example, intents can perform translations or export metrics based on some observed state of the cluster. A resource bundled with a state intent is called a "state resource".

To scaffold the intent code for a resource, run `edabuilder create intent --resource MyCoolKind --type config` (or `--type state`). `edabuilder` creates either a config or a state intent for a resource, not both. The intent files are created under `intents/<kind>/`, with the kind in lowercase (`intents/mycoolkind/`). They include the entrypoint in `config_intent.py` or `state_intent.py`, a `handlers.py` that selects a handler, and the handlers themselves: `eda.py` for logic that works on EDA resources, and `srl.py` and `sros.py` for SR Linux and SR OS node configuration.

After creating an intent, your manifest is kept up-to-date with the appropriate scripts and trigger events.

## Creating a version

During the lifetime of your app, you may need to add versions to your API, for example, when you plan to introduce backward-incompatible changes. To create a new API version, run `edabuilder create version --name <version>`. To copy API resources from a previous version, use `--from-version <old-version>`. With this option, edabuilder scaffolds a boilerplate migration script for each resource in the old API version. The API version in the manifest specification is automatically updated to the new version, and conversion scripts are tracked in the manifest.

Always use `edabuilder create version` to move your app to a new API version, and don't edit `spec.version` in the manifest by hand. The manifest version must match an existing `api/<version>` directory, otherwise `edabuilder generate`, and every command that runs it such as `deploy`, fails:

```text
manifest version "v1alpha2" is invalid for API directory "<app-directory>/api/v1alpha2": version v1alpha2 doesn't exist
```

`create version` also copies the [table schemas](#defining-table-schemas) of the source version (the current version, or the one you pass with `--from-version`) to `tableschemas/<version>/`. Once your app has table schemas, the manifest version must exist there as well:

```text
manifest version "v1alpha2" does not exist in table schemas directory "<app-directory>/tableschemas/v1alpha2"
```

## Generating your app

`edabuilder generate` is an idempotent command designed to keep any generated code in your app up-to-date. It uses your API resources as input to generate a python SDK under `api/<apiversion>/pysrc`, CRDs and OpenAPI. It also ensures your manifest is up-to-date.

The comments on your API types and fields become docstrings in the generated Python classes, so your editor shows the field descriptions while you write intent code.

Many of the other subcommands use `generate` under the hood, so it's likely you won't have to run it explicitly very often.

## Adding app settings

There are two `edabuilder` commands which allow you to provide install-time settings for your application. For instance, if your app includes a resource, (e.g. a k8s deployment) for which you want the user to be able to specify configurable parameters like CPU limit, etc.

The first command, `edabuilder generate appsettings`, will evaluate all CRs that are linked in your app's Manifest and look for settings annotations. A setting is annotated with `# app-set: ${<setting name>}`. To continue the example of a CPU limit set for a Deployment resource, the Deployment CR linked in the Manifest would look something like:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-controller
spec:
  # omitted for brevity
  containers:
    - image: ghcr.io/your-container-image-uri
      resources:
        limits:
          cpu: "4" # app-set: ${controllerCpuLimit}
```

Where the setting JSON name is `controllerCpuLimit` and its default value is `"4"`.  
After gathering all the settings you have annotated in your app CRs, `edabuilder` will collect these in a single Go struct that becomes the source of truth for your settings' OpenAPI specification. This struct, `AppSettingsSpec`, is located at `<app-root>/settings/appsettings_types.go`. For the CPU limit example above, this is the resulting struct:

```go
// AppSettingsSpec defines the desired state of AppSettings.
type AppSettingsSpec struct {
    // Document the 'ControllerCpuLimit' setting here, so it shows up nicely in your generated OpenAPI spec.
    // +kubebuilder:default="4"
    // +eda:ui:title="ControllerCpuLimit"
    ControllerCpuLimit string `json:"controllerCpuLimit,omitempty"`
}
```

You should manually review and edit this struct to make sure the documentation comments and field types are correct before continuing. Given that a single structure defines the app settings means that the settings' names should be unique across all CRs of your app.

/// note | Iterating on settings

The `generate appsettings` command is strictly meant for the initial scaffolding of the application' settings structure. Rerunning this command (which requires the `-f` flag) is a destructive operation, in the sense that it will revert all manual changes you may have done in `AppSettingsSpec`.

If you have already scaffolded the settings and made updates to the `AppSettingsSpec` struct and would like to add a new setting, then simply add a field to the struct for your new setting and **do not** rerun the `generate appsettings` command.

///

Once you're done documenting your app settings, you can finalize your app settings for the EDA Store with the second command, `edabuilder generate appsettings-openapi`. It will generate an OpenAPI spec under `<app-root>/appsettings-openapi/`. Your Manifest will be updated automatically to include this file.

Your app is now ready to be installed by the EDA Store with install-time settings.

/// warning | Installing with a non-default value of a setting

App settings can be provided directly in the [AppInstaller workflow](../../apps/index.md#installing-apps) or at the app install time in the EDA UI.

To provide a custom value for a setting in the workflow, add the `<setting-name>: <custom-value>` key-value pair to the list entry of the appropriate app in the Workflow's `spec.input.apps[*].appSettings` map.
Here is an example Workflow to install some app with a custom value for the `controllerCpuLimit` setting:

///  details | Install Workflow
     type: subtle-note

```yaml
apiVersion: appstore.eda.nokia.com/v1
kind: AppInstaller
metadata:
  name: app-install-workflow-with-settings
  namespace: eda-system
spec:
  operation: install
  apps:
    - appId: <your-app-with-cpu-limit-setting>
      catalog: <your catalog>
      version:
        value: v0.0.0
      appSettings:
        controllerCpuLimit: "8"
```

///

///

## Defining table schemas

Besides resources, your app can describe the tables it writes to in EDB. There are two kinds:

* an EDB table schema, for a table that your state scripts write their own data to
* client tables and client providers, which feed the [client tables](../../user-guide/client-engine.md) where EDA correlates endpoint information from several sources

Like resources, you define them as Go structs, and `edabuilder generate` turns them into what EDA installs with your app. The structs live per API version in `tableschemas/`:

```text
tableschemas/
└── v1alpha1/
    ├── clientproviders/
    ├── clienttables/
    └── dbschemas/
```

### EDB tables

A [state script](scripts/state.md) can store its own data in EDB with `update_db`. An EDB table schema tells EDA which fields the entries of that table have, so that you can inspect the table with `edactl schema` and through the API, like the tables of EDA itself.

Scaffold the schema with the path of the table in EDB, without keys:

```shell
edabuilder create dbschema --table .namespace.node.normal.my_app_eda_local.v1alpha1.history
```

This table holds one entry per node. Include your app's group and API version in the path, as EDA's own apps do, so it doesn't clash with tables of other apps.

The command creates `tableschemas/v1alpha1/dbschemas/namespace_node_normal_my_app_eda_local_v1alpha1_history_api.go` with a struct named after the table. Replace the placeholder field with the fields of your entries:

```go
// namespacenodenormalmy_app_eda_localv1alpha1history is the Schema for the .namespace.node.normal.my_app_eda_local.v1alpha1.history API
type namespacenodenormalmy_app_eda_localv1alpha1history struct {
	metav1.TypeMeta   `json:",inline,omitempty"`
	metav1.ObjectMeta `json:"metadata,omitempty"`

	// Banner is the login banner that was configured on the node.
	Banner string `json:"banner"`
	// ChangedAt is when the banner was last changed.
	ChangedAt string `json:"changedAt,omitempty"`
}
```

Keep the name of the struct: the schema file that `edabuilder generate` creates under `openapiv3/` is named after it, and the manifest refers to that file:

```yaml
spec:
  components:
    - dbSchema:
        schema: my_app/openapiv3/eda_oas_my-app.eda.local_namespacenodenormalmy_app_eda_localv1alpha1histories.json
        table: .namespace.node.normal.my_app_eda_local.v1alpha1.history
```

When you install your app, EDA registers the schema for the table. You can check it with `edactl schema <table>`.

/// note | Apps created with an earlier `edabuilder`
Earlier versions of `edabuilder` created these files in `api/<version>/dbschemas/`. Move them to `tableschemas/<version>/dbschemas/`. If you leave them in the old directory, `edabuilder generate` ignores them and removes their schema file from `openapiv3/`. The manifest still refers to that file, so the next build of your app fails with `failed building component` for the `dbSchema` component and `no such file or directory` for the schema file.
///

### Client tables and providers

A client table collects information about the endpoints on the network from one or more client providers. Each provider contributes its own fields to the entries it reports. The [client tables](../../user-guide/client-engine.md) page explains the concepts. Your app can define a new client table, act as a provider for an existing one, or both.

The examples in this section come from the Network Client Provider app, which defines the `networks` client table and an LLDP provider for it. Its API version is `v1`. To contribute fields to the `networks` table from your own app, you only need the provider part. If your app defines a table of its own, give it a different name.

To define a client table, run:

```shell
edabuilder create clienttable --name networks
```

In the new `tableschemas/v1/clienttables/networks_client_table_api.go`, define the keys that identify an entry. Providers use them to match their data to existing entries:

```go
// NetworksClientTableSpec defines the correlation keys for the `Networks` ClientTable.
// +eda:clienttable:tableName=Networks
type NetworksClientTableSpec struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitzero"`

	// The MAC address of the discovered client.
	// +kubebuilder:validation:Required
	// +eda:ui:title="MAC"
	Mac string `json:"mac"`

	// The IP address of the discovered client.
	// +kubebuilder:validation:Required
	// +eda:ui:title="IP"
	IP string `json:"ip"`

	// The EDA BridgeDomain on which this endpoint is learned.
	// +kubebuilder:validation:Optional
	// +eda:ui:title="BridgeDomain"
	BridgeDomain string `json:"bridgeDomain"`

	// The IP Router (VRF) associated with this endpoint through an IRB interface.
	// +kubebuilder:validation:Optional
	// +eda:ui:title="Router"
	Router string `json:"router,omitempty"`
}
```

To contribute fields to a client table, create a client provider for it:

```shell
edabuilder create clientprovider --table networks --name lldp
```

Add your fields to the struct in `tableschemas/v1/clientproviders/lldp_client_provider_api.go`:

```go
// LldpClientProviderSpec defines the fields written by the `Lldp`
// ClientProvider into each entry under its provider sub-key.
// +eda:clientprovider:providerName=Lldp
// +eda:clientprovider:tableName=networks
type LldpClientProviderSpec struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitzero"`

	// The hostname of the client.
	// +kubebuilder:validation:Optional
	// +eda:clientprovider:normalized
	// +eda:ui:title="Hostname"
	Hostname string `json:"hostname,omitempty"`

	// The interface name of the client.
	// +kubebuilder:validation:Optional
	// +eda:ui:title="Client interface name"
	ClientInterface string `json:"clientInterface,omitempty"`

	// The LLDP system description of the client.
	// +kubebuilder:validation:Optional
	// +eda:ui:title="System description"
	SystemDescription string `json:"systemDescription,omitempty"`

	// ConfidenceLevels holds the per-field confidence percentages for this entry.
	// The LldpProviderConfidenceLevels type is generated by
	// `edabuilder generate` from the fields on this spec.
	// +eda:clientprovider:confidenceLevels
	// +eda:ui:title="Confidence Levels"
	// +eda:ui:visibleif=false
	ConfidenceLevels LldpProviderConfidenceLevels `json:"confidenceLevels,omitzero"`
}
```

The annotations on the fields:

* `+eda:clientprovider:normalized` makes EDA merge the field with the same field of other providers into the [normalized client table](../../user-guide/client-engine.md#normalized-fields). Here, EDA merges the hostname that LLDP reports with the hostname from other providers.
* `+eda:clientprovider:normalizedFieldName` sets the name of the field in the normalized table if it differs from the name of your field.
* `+eda:ui:title` sets the label of the field in the UI. Unlike resource fields, provider fields don't need one.

For example, a DHCP provider for the `networks` table can report the host name that a client sends in its DHCP request as `dhcpHostname`. To merge it with the `hostname` of the other providers, set `normalizedFieldName`:

```go
	// The host name that the client sent in its DHCP request.
	// +kubebuilder:validation:Optional
	// +eda:clientprovider:normalized
	// +eda:clientprovider:normalizedFieldName="hostname"
	// +eda:ui:title="DHCP hostname"
	DhcpHostname string `json:"dhcpHostname,omitempty"`
```

The entries of the DHCP provider keep the field as `dhcpHostname`. In the normalized table, EDA merges the value into `hostname`, together with the hostname that the LLDP provider reports.

`edabuilder` scaffolds the `+eda:clientprovider:tableName` marker on the struct with the resource name of the table.

Don't edit the `ConfidenceLevels` field or its type. `edabuilder generate` keeps the type in `zz_generated.lldp_client_provider_confidence_levels.go` in sync with your fields, with a confidence level for each of them. It also adds a chip to each field that shows the confidence level of the field in the UI.

From these structs, `edabuilder generate` creates a `ClientTable` and a `ClientProvider` resource in `resources/generated/`, and the manifest installs them with your app. For the table above:

```yaml title="resources/generated/clienttables/networks_client_table.yaml"
apiVersion: core.eda.nokia.com/v1
kind: ClientTable
metadata:
  name: networks
spec:
  keys:
    description: NetworksClientTableSpec defines the correlation keys for the `Networks`
      ClientTable.
    properties:
      bridgeDomain:
        description: The EDA BridgeDomain on which this endpoint is learned.
        title: BridgeDomain
        type: string
      ip:
        description: The IP address of the discovered client.
        title: IP
        type: string
      mac:
        description: The MAC address of the discovered client.
        title: MAC
        type: string
      router:
        description: The IP Router (VRF) associated with this endpoint through an
          IRB interface.
        title: Router
        type: string
    required:
    - ip
    - mac
    type: object
  version: v1
```

`edabuilder generate` overwrites the files in `resources/generated/`, so make your changes in the Go structs. `edabuilder` derives the resource name from `--name`: `--name myEndpoints` creates a table named `my-endpoints`.

These schemas describe the entries of a client table; they don't create them. Your provider writes its entries at runtime, under `.namespace.clienttables.v1.<table>.<table-version>{<keys>}.provider-<provider>`, where `<table-version>` is the `version` of the `ClientTable` resource. The LLDP provider, for example, writes under `.namespace.clienttables.v1.networks.v1{<keys>}.provider-lldp`. To see the resulting schema of the table, run `edactl schema .namespace.clienttables.v1.networks.v1`.

## Building app documentation

Each app stores Markdown documentation in its `docs` directory. See [Application Components](components.md#documentation). You need Docker or Podman because `edabuilder` renders the pages with MkDocs in a container.

To preview the pages while you write them, serve them locally:

```shell
edabuilder docs serve
```

The site is available at `http://localhost:8000`. To use another port, add `--port <port>`.

To build the site into a directory, for example to host it on your own web server, run:

```shell
edabuilder docs build --destination out
```

From the project root, the command builds one site for all apps. From an app root or with `--app <app-directory>`, it builds documentation for that app only. Repeat `--app` to combine several apps.

The destination directory contains:

* `site/`: the HTML site, with a directory per app named after the app group, for example `my-app.eda.local/`.
* `md/`: the Markdown pages of each app, with the variables, macros, and snippets filled in.

`edabuilder` writes only to an empty or nonexistent destination directory, or one that contains a previous build. It marks each build with a `.edabuilder-docs` file. It replaces a previous build only after the new build succeeds. For any other directory, the command stops:

```text
out does not look like a previous docs build, refusing to overwrite
```

`docs build` runs MkDocs in strict mode. Warnings, for example a link to a missing page, fail the build. To build the site despite warnings, add `--no-strict`. If MkDocs fails, `edabuilder` shows the MkDocs output and exits with the MkDocs exit code. Add `--verbose` to show the MkDocs output for a successful build.

Both commands run an MkDocs container image from `ghcr.io/eda-labs`. To use another image, for example from a mirror, add `--image <image>`.

## Configuring deploy targets

The `edabuilder deploy` can be customized through a configuration file located at `~/.config/edabuilder/config.yaml`[^3]. This file lets users define _deploy targets_, pairs of OCI registries and application catalogs from which they can choose when deploying an app. The configuration file is structured as follows:

```yaml
# a map of named deploy targets
deploy-targets:
  internal-target: # first deploy target
    # Is authentication required to read from both registry and catalog?
    # When set to false or omitted, indicates that the registry/catalog are public
    read-authentication: false
    registry:
      # URL of your registry, i.e. [<scheme>]<fqdn>[:port]
      url: corporateregistry.internal
      # Whether to skip TLS verification for the registry [default: false]
      skip-tls-verify: true
    catalog:
      # URL of your catalog repo, i.e. [<scheme>]<fqdn>[:port]/<repository>.git
      url: https://gitlab.mycorp.internal/dev/eda-apps.git
      skip-tls-verify: true
 
  external-target: # second deploy target
    registry:
       url: ghcr.io
    catalog:
      url: https://github.com/someorg/eda-apps.git

# the name of the currently active deploy target
# in-cluster is a special value that indicates the in-cluster deploy target
current-deploy-target: in-cluster
```

The deployment targets are defined in the `config.yaml` file in the edabuilder config directory using the following top level keys:

* `deploy-targets` - a YAML object that is a map of deploy target configurations.
* `current-deploy-target` - a string value that matches one of the configured deploy-target names. Defaults to in-cluster which is a reserved name for a deploy target being the EDA cluster itself, with the dev registry and dev catalog deployed in it.

### `in-cluster` deploy target

The default deploy target is the `in-cluster` target, which is a reserved name for the OCI registry and Catalog deployed by `edabuilder` in the EDA cluster itself. The `edabuilder deploy` command will use this target by default if no other target is specified.

### Current deploy target

After you have added the desired deploy targets to the `config.yaml` file, you can set the current deploy target by running either by specifying its name in the configuration file, or using the CLI command:

```bash
edabuilder deploy use-target <target-name>
```

To reset the current deploy target to the default `in-cluster` target, you can run:

```bash
edabuilder deploy reset-target
```

### Read authentication

Both the catalog and registry may require authentication for cloning or fetching. Private Git repositories and private registries always require authentication. This means that, for the app store to pull the corresponding artifacts, a secret containing the necessary authentication or token data must be provided.

However, when using public registries and catalogs, users do not need to provide authentication data for read operations.

To provide this flexibility, the `read-authentication` Boolean setting is available at the deploy-target level.

* When set to `false` (or when not present), both the catalog and registry are considered public, allowing read operations without authentication.
* When set to `true`, authentication is required to read from the registry and catalog. During the `deploy` command, a prompt appears asking whether `edabuilder` should configure the necessary secrets using authentication data you previously provided with the `edabuilder login registry` or `edabuilder login catalog` commands (stored in `~/.config/edabuilder/auth.json`[^4]).

If you choose "Yes," the matching authentication data is provisioned as a Kubernetes secret and referenced in the corresponding catalog or registry. If you select "No," no secrets are configured, and you are prompted to create these secrets manually.

## Configuring targets

Define named targets under `targets` in `~/.config/edabuilder/config.yaml`[^3] for `edabuilder sign app` and `edabuilder copy app`. Each target pairs an OCI registry with a Git catalog:

```yaml
targets:
  staging:
    registry:
      # Registry host and optional repository prefix
      url: registry.example.com/staging
    catalog:
      url: https://git.example.com/eda/staging-catalog.git
      # Optional; defaults to the catalog's default branch
      branch: release
  production:
    registry:
      url: registry.example.com/production
    catalog:
      url: https://git.example.com/eda/catalog.git
```

Set `registry.url` to a registry host, optionally followed by a repository path. Use the image prefix shared across the apps in that target. In the example, `staging` and `production` use different repository prefixes on the same registry.

The optional `catalog.branch` field selects the Git branch that `sign app` and `copy app` read and update. If you omit `branch`, they use the catalog's default branch. The EDA Store reads non-default branches only when you list them on the `Catalog` resource (see [Selecting Catalog Branches](../custom-catalog.md#catalog-branches)).

Targets are separate from [deploy targets](#configuring-deploy-targets): `edabuilder deploy` reads `deploy-targets`, whereas `sign app` and `copy app` read `targets`. Both sections can reference the same registry and catalog.

A target has no TLS, authentication, or mirror settings. Instead, `edabuilder` uses the credentials and `--skip-tls-verify` setting saved with `edabuilder login registry` and `edabuilder login git` (see [Build and Publish](build-publish.md#building-an-oci-app-image)). Configure a registry mirror with `edabuilder login registry --mirror`.

[^1]: For more information on packaging, publishing and iteratively deploying apps, refer to [Build and Publish](build-publish.md)
[^2]: For an example of how Python API of an existing app can be imported into your app, refer to [Building Abstractions](scripts/building-abstractions.md#dependencies).
[^3]: You can provide a custom location for this file by setting the `EDABUILDER_CONFIG` environment variable.
[^4]: You can provide a custom location for this file by setting the `EDABUILDER_AUTH_CONFIG` environment variable.