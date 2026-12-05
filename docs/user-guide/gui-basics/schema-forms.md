# Schema forms

Schema forms allow you to create or edit a resource from the EDA UI with helpful features such as autocompletion, inline descriptions, and input validation. This section highlights some design details of the schema forms.

/// admonition | Terminology
    type: subtle-note

We use the term "*schema* form" because the layout and features are driven by the resources' OpenAPI schema; including Kubernetes and EDA annotations the EDA app developer generates with `edabuilder`. This is part of EDA's extensible architecture.

///

Schema forms use a two-column design: the field names appears on the left column and the user input on the right. Fields which are arrays of objects are displayed as a data grid.

Every field exists within a collapsible section (or "container"), such as **Metadata** and **Specification**. Use the chevron beside a section name to show or hide its fields. Forms may also have optional containers, indicated by a toggle switch beside the section name. The toggle disables or enabled the section, changing the resource content.

The **Outline** panel on the left lists the form hierarchy so you can jump to sections or specific fields.

-{{image(url="../graphics/schemaform.png", title="Schema form", shadow=true, padding=20)}}-

## Input selection from data grids

For resource inputs fields (those which autocomplete a resource name) and query inputs fields (those with query type autocompletion), a data grid icon is visible beside the input field.

When you click on the data grid icon, a table opens that contains the relevant resources for that input field. You can use typical filtering mechanisms to refine the list from which you can select the resources.

## Label selector previews

For label selector fields (those which autocomplete a label selector), a preview icon opens a data grid that lists resources that match the specified label selectors. This allows the user to confirm their label selector is correct before committing or dry-running the resource change.

## Split view panel

The **Split view** panel on the right displays the resource in either YAML or JSON format.

You can switch between YAML and JSON format by clicking the menu buttons. To hide the split view, click the active button. You can also use hotkeys `shift-y` and `shift-j` to toggle YAML and JSON views, respectively.

## Advanced toggle

<!-- EDA-5346 Advanced fields in schema forms -->

The **Advanced** toggle appears in upper right of the Nokia EDA UI schema form, when the resource definition includes advanced fields. This option allows you to toggle between viewing advanced fields on the page or limiting the view to the basic fields.

-{{image(url="../graphics/advanced-toggle-26-12-1.png", title="Advanced field toggle", shadow=true, padding=20)}}-
