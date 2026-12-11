---
resource_name: JiraInstance
resource_name_plural: jirainstances
resource_name_plural_title: Jira Instances
resource_name_acronym: JI
crd_path: docs/apps/jira.eda.nokia.com/crds/jira.eda.nokia.com_jirainstances.yaml
icon: auto-crd
---

# Jira Instance

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

Connection to a Jira Cloud site. The referenced Secret must contain `email` and `token`.

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
