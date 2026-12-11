---
resource_name: ClusterJiraInstance
resource_name_plural: clusterjirainstances
resource_name_plural_title: Cluster Jira Instances
resource_name_acronym: CJ
crd_path: docs/apps/jira.eda.nokia.com/crds/jira.eda.nokia.com_clusterjirainstances.yaml
icon: auto-crd
---

# Cluster Jira Instance

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

Jira site used by cluster-wide issue generators. The Secret stays in the same namespace as this resource.

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
