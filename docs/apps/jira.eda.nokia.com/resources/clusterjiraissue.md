---
resource_name: ClusterJiraIssue
resource_name_plural: clusterjiraissues
resource_name_plural_title: Cluster Jira Issues
resource_name_acronym: CJ
crd_path: docs/apps/jira.eda.nokia.com/crds/jira.eda.nokia.com_clusterjiraissues.yaml
icon: auto-crd
---

# Cluster Jira Issue

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

Same generator as JiraIssue, subscribed across namespaces. `instance` refers to a ClusterJiraInstance.

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
