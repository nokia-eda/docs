# Gitlab Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/gitlab ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

Creates Gitlab pipelines and issues.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`ClusterGitlabInstance`](resources/clustergitlabinstance.md)
* [`ClusterGitlabIssue`](resources/clustergitlabissue.md)
* [`ClusterGitlabPipeline`](resources/clustergitlabpipeline.md)
* [`CreateGitlabIssue`](resources/creategitlabissue.md)
* [`GitlabInstance`](resources/gitlabinstance.md)
* [`GitlabIssue`](resources/gitlabissue.md)
* [`GitlabPipeline`](resources/gitlabpipeline.md)
* [`RunGitlabPipeline`](resources/rungitlabpipeline.md)

</div>
</div>
///
