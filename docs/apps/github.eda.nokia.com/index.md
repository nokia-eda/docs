# Github Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/github ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

Creates GitHub workflows and issues.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`ClusterGitHubAction`](resources/clustergithubaction.md)
* [`ClusterGitHubInstance`](resources/clustergithubinstance.md)
* [`ClusterGitHubIssue`](resources/clustergithubissue.md)
* [`CreateGithubIssue`](resources/creategithubissue.md)
* [`GitHubAction`](resources/githubaction.md)
* [`GitHubInstance`](resources/githubinstance.md)
* [`GitHubIssue`](resources/githubissue.md)
* [`RunGithubWorkflow`](resources/rungithubworkflow.md)

</div>
</div>
///
