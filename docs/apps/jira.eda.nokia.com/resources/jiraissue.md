---
resource_name: JiraIssue
resource_name_plural: jiraissues
resource_name_plural_title: Jira Issues
resource_name_acronym: JI
crd_path: docs/apps/jira.eda.nokia.com/crds/jira.eda.nokia.com_jiraissues.yaml
icon: auto-crd
---

# Jira Issue

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

Generator that opens one Jira issue per matching alarm or query row in this namespace. Summary and description are Go templates. Description is stored as Atlassian Document Format.

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
