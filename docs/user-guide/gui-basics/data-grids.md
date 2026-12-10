# Data grids

Many pages in the Nokia EDA UI display lists featuring rows and columns of data. The options described here for managing such data grids are common to most data grids in the Nokia EDA UI.

/// admonition | Note
    type: subtle-note
Some lists include special options uniquely available for lists of particular data. Those options are described in the topics pertaining to those lists.
///

-{{image(url="../graphics/sc0212.png", title="A sample data grid with controls", shadow=true, padding=20)}}-

Table: Data grid controls

|\#|Name|Function|
|:---:|----|--------|
|1|Row selectors|Use these to select one or more individual rows.<br>**Note:** You can use the space key to toggle the focused (active) check box in the row.|
|2|Multiple row selector|Use this to toggle between selecting all rows, and un-selecting all rows.|
|3|Text string filter|Enter an alphanumeric string to filter the list based on matching values in that column.|
|4|Selection filter|Select a value to filter the list based on matching values in that column.|
|5|Filter applied indicator|When a dot is superimposed on the Filter icon, this field is currently applying a filter to the displayed list.|
|6|Table row actions|An example of the actions menu that is displayed after clicking the **Table row actions** button.|
|7|Table settings &amp; actions button|Click to open the menu of standard table actions, as well as the list of multi-row actions available for this table.|
|8|Information panel|Like other pages in Nokia EDA, this panel displays detailed information about the selected object – in this case, the row or rows that are selected in the data grid.|
|9|Table row actions button|Click to select from a set of actions specific to the data in that row.|
|10|Row and selection counter|Indicates the total number of rows, and the number of rows that are currently selected.|
|11|Category counter|The Alarms data grid shown as an example includes an indicator of how many alarms in the full list belong to each severity category.|

## Nested columns

Columns may be collected into groups; in this case, individual columns are nested within a higher-level column for that group. For example, several columns pertaining to resource metadata are nested within a **Metadata** column.

-{{image(url="../graphics/sc0213.png", title="Nested columns for metadata", shadow=true, padding=20)}}-

## Managing displayed columns

For any table, you can select which columns are displayed and which are hidden from view.

In the list of standard table actions, click **Manage columns** to open a Manage columns form. This form lists all available columns; those checked are included in the data grid, and those unchecked are excluded. By default, some possible columns may already be excluded from view.

Select or un-select the available columns and click **Apply** to close the form and update the data grid display based on your selections.

To rearrange the position of a column, click the column header and drag it to its new position.

To restore the default configuration for the data grid, click the **Table settings &amp; actions** button and select **Reset column layout** from the action list.

If the set of columns exceeds what can be shown at one time in the display area, the Nokia EDA UI adds a scroll bar to the bottom of the data grid. Scrolling horizontally moves all columns to the left or right as you would expect.

For most data grids, the **Name** and **Namespace** columns are pinned to the left by default. When scrolling horizontally, these columns remain visible at the left edge of the display.

## Dynamic display for namespace column

Many data grids include a column for Namespace, which identifies the particular namespace associated with each row.

However, if you have selected a single namespace in the **Namespace** selector on the top bar, then the Namespace column is automatically hidden on the data grid. Because all namespace values would match the selected namespace, displaying the column is not useful.

**Related information**  

- [Namespaces](../namespaces.md)

## Pinning columns

You can pin one or more columns to the left or right side of a data grid. Pinned columns continue to display even as the rest of the data grid scrolls to the left or right.

The set of pinned columns is bounded by a vertical gray line on their right edge.

In most data grids, the **Name** column is pinned by default. However, the default pinned columns can vary by page.

To pin additional columns, click any column header and drag it into the pinned area. To un-pin a column, click the column header and drag it out of the pinned area.

## Sorting

For any table, you can sort the row order based on the values in any column by clicking on the title for that column. Nokia EDA displays a sorting icon next to the column title to indicate that sorting is active.

Clicking on the title again toggles between ascending and descending order.

To sort by multiple columns, shift-click a series of column titles. Doing so has the following effects:

- adds each successive column to the sort order
- displays the sorting icon next to each column title
- displays a number next to each column title to indicate its rank in the overall sorting order

To clear all sorting from the data grid, click the **Table settings &amp; actions** button and select **Clear sorting** from the action list.

## Filtering

You can filter the displayed data to include only those with specific values in one or more columns:

- For columns that display text, you can type any alphanumeric string in the field at the top of the column. The list is filtered only to show rows with the selected value in that column.
- For columns that display only a predetermined set of values, you can use a drop-down list to click a value. The list is filtered only to show rows with the selected value in that column.
- For columns that display numbers, you can click the **Filter** icon to build a logical filter. The filter menu allows you to choose an operator and a value, and then add additional operator/value combinations to create a complete logical expression. The list is filtered only to show rows with the selected value in that column.

To clear all filtering from the data grid, click the **Table settings &amp; actions** button and select **Clear filters** from the action list.

### Advanced filtering

For EQL-based data grids such as alarms, resources, and queries, you have the option of filtering using the Nokia EDA query language (EQL). To switch to advanced filtering, select **Advanced filtering** from the **Table settings &amp; actions** menu.

-{{image(url="../graphics/advanced-filtering.png", title="Advanced filtering for data grids", shadow=true, padding=20)}}-

The text input bar supports the EQL `where` clause syntax. For information about how to use EQL, see [Nokia EDA query language](../eda-query-language.md)

/// admonition | Note
    type: subtle-note
Switching from advanced to basic mode will clear existing filters.
///

## Export to file

For EQL-based data grids such as alarms, resources, and queries, an **Export as** action is available in the **Table settings and actions** menu. Use this to download data from the currently displayed table as a **YAML**, **JSON**, or **CSV** file.

/// admonition | Note
    type: subtle-note

For resource and alarm datagrids, the export can include all results from the EDA database (EDB). For large datasets export may take several minutes.<br>Select **Use applied filter** to exclude rows from the export.<br>Select **Include only visible columns** to exlude columns from the export.

For the **Query builder** and dashboard datagrids, the export is limited to 1000 rows. This is done to support all EQL features in the export, such as sorting & aggregation.

///

For datagrids not EQL-based, an **Export to CSV** action is available. This export is performed client-side, and is limited to the rows and columns visible in the UI.

## Using the column menu

For some data grids, when you hover a column heading, a **Menu** icon displays.

-{{image(url="../graphics/column-menu.png", title="Column menu", shadow=true, padding=20)}}-

From the column menu, you can select from the following options:

- **Sort by ASC** and **Sort by Desc**: sort by ascending and descending order
- pin to the left or to the right
- **Filter**: click to open a **Multiple Filters** form where you can create multiple filters.
- group columns by the selected title
- hide the column
- **Manage columns**: opens a form where you can do one of the following:
  
      - select the columns to display
      - search for a column
      - select to show or hide all columns

<!-- EDA-4049 switch between raw and UI rendered data -->
## Switching to raw value for column headings

By default, the Nokia EDA UI displays user-friendly versions of the field names and values.

For EQL-based data grids such as alarms and resources, you can switch to the raw API field names and values. This is useful when using the UI as reference for API calls and EQL queries.

To switch to raw values, select **Show raw values** from the **Table settings &amp; actions** menu.

-{{image(url="../graphics/raw-values.png", title="Raw values for UI titles", shadow=true, padding=20)}}-

To return to the UI rendered values, click **Show user-friendly values** from the **Table settings &amp; actions** menu.

## Common data grid actions

The following options are available for the menu of **Table settings and actions** for any table in the Nokia EDA UI.

<!-- EDA-5677: Column width improvement; updated "Save column layout" bullet -->

- **Clear sorting**: select to remove all sorting from all columns.
- **Clear filters**: select to remove all filters from all columns.
- **Manage columns**: for any table, the displayed columns may be a subset of all available columns. Select this option to view a list of all possible columns, and enable or disable any items.
- **Autosize all columns**: if you have previously adjusted the width of any column, select this option to restore all columns to their default width.
- **Save column layout**: select to save the column selection and column width for the table on this page. Select **Include column widths** or **Include applied filters** or both. These settings are saved as part of your user account and are retained in future sessions until you change them or reset the column layout.
- **Reset column layout**: select to restore the column layout to the default settings.

/// admonition | Note
    type: subtle-note
In addition to the common actions described above, the list of actions may also include:

- Multi-row actions that can be applied to multiple selected items simultaneously.
- Special actions that are unique to specific types of resources.
- Bulk edits, which allow you to modify multiple selected items in the same way.
///

### Multi-row actions

Some tables support actions that can be simultaneously applied to all selected rows. When available, these actions are displayed under a sub menu of the **Table settings and actions** menu.

-{{image(url="../graphics/sc0214-26-4-1.png", title="Multi-row actions for alarms list", shadow=true, padding=20)}}-

### Special actions

Some tables support special actions appropriate to the particular data displayed in the list. When available, these actions are displayed under a sub menu of the **Table settings and actions** menu.

-{{image(url="../graphics/sc0215.png", title="Special actions for workflows", shadow=true, padding=20)}}-

## Counters

All resource data grids throughout the Nokia EDA UI contain counters for alarms and deviations. Each of these counters appears as a column in the data grid.

The Alarm column displays the number of active alarms, per severity, that are raised against the specified resource:

- critical
- major
- minor
- warning

For node resources, the alarm counters include alarms raised against the resource and alarms where the node is listed as an affected target.

The Deviation column displays the number of deviations associated with the specified resource.

## Information panel <span id="btn_information"></span>

Data grids include an **Information** panel. You can open this panel by clicking the Expand/Contract control at the middle right of any grid or with the `i` hotkey.

The Information panel displays information about any selected object on the corresponding grid.

To enhance readability, fields that would contain no information are excluded from the information panel.

-{{image(url="../graphics/sc0206.png", title="An example of an expanded information panel, showing the collapse control", shadow=true, padding=20)}}-

## Bulk edits <span id="bulk-edits"></span>

To aid on those occasions where you need to make the same change to multiple items, some data grids include a **Bulk edit** option.

-{{image(url="../graphics/sc0216.png", title="Actions for the nodes list", shadow=true, padding=20)}}-

The **Bulk edit** option allows you to:

1. Select a set of objects in a list.

2. Configure a set of properties they all share in common to be removed, added, or replaced.

3. Apply those same changes to all of the selected objects (immediately as a commit, or later as part of a transaction).

After you select all of the objects that are the subject of your change (using the check box at the left of each row), selecting the **Bulk edit** option from **Table settings &amp; actions** opens the **Bulk edit** page.

The **Bulk edit** page indicates the number of objects selected, and lists all of the editable properties those objects share. For each property, a check box allows you to select it for modification.

After an item has been selected for editing, a drop-down control allows you to choose the type of change to make, and a field displays the specific changes you have indicated for that property.

<!-- EDA-3520 Review selected resources in bulk edit -->

The **Selected items** split view button displays the selected items you are making changes to. You can deselect items from this list to exclude them from the bulk edit.

-{{image(url="../graphics/ui-basics-bulk-edits.png", title="The bulk edits page", shadow=true, padding=20)}}-

Table: Elements of the **Bulk edit** page

|Item|Description|
|:---:|-----------|
|1|The page name and the type of selected objects that are subject to these bulk changes after they are committed.|
|2|A list of modifiable properties for the selected objects.|
|3|The metadata, in this case, the **Labels** field is selected for modification. Because the field has been selected for modification, the actions drop-down list is displayed. Available options are specific to the **Labels** field.|
|4|The **Selected items** split view displays the selected items and allows you to select or deselect items from the list. This view can be collapsed.|
|5|After configuring the set of changes for all parameters, choose from among the standard Commit options for this bulk edit:<ul><li>**Commit** to immediately apply the changes on this Bulk edit page.</li><li>**Add to basket** to store these changes to be processed later as part of a transaction (which can include other accumulated commits to be applied as part of the same operation).<li>**Dry run** to test your changes, so you can reveal and resolve any issues before proceeding.<li> **Commit without pipeline** to apply the changes without running pipelines.|

The actions available for a specific parameter as part of a bulk edit depend on the type of data being modified.

### Bulk edits for single-value fields

Single-value fields are those that contain integers, strings, or enums (single selections from a drop-down list).

- **Add**: the new value supplied as part of the edit is written to the selected field.
- **Remove**: any current values in the selected field are deleted.

/// admonition | Note
    type: subtle-note
If a field is required, the **Remove** option is not available.
///

-{{image(url="../graphics/sc0251.png", title="Bulk edit options for an optional text field", shadow=true, padding=20)}}-

### Bulk edits for maps

Maps type fields are collections of key-value pairs. Supported bulk edit options can be based on the key, or on the field as a whole.

- **Replace all** overwrites the current set of objects with the values supplied as part of the edit.
- **Remove all** removes all objects in the array. This is only available for optional arrays.
- **Add by key** appends new values supplied as part of the edit to the current set. If a key used in the new values matches that of an existing key-value pair, the existing value is overwritten with the new value.

### Bulk edits for labels

Labels are a special case of maps with support for "Remove by key" in addition to the other map actions.

- **Replace all** overwrites the current set of objects with the values supplied as part of the edit.
- **Remove all** removes all objects in the array. This is only available for optional arrays.
- **Add by key** appends new values supplied as part of the edit to the current set. If a key used in the new values matches that of an existing key-value pair, the existing value is overwritten with the new value.
- **Remove by key** removes objects from the current set that match the specified key.

-{{image(url="../graphics/sc0252.png", title="Bulk edit options for a label field", shadow=true, padding=20)}}-

## Comparisons

In resource data grids, you can compare two resources by selecting **Compare** from the **Table settings &amp; actions** menu. Doing so displays the selected resources side by side in YAML format.

-{{image(url="../graphics/data-grids-compare-resources.png", title="Resource comparison", shadow=true, padding=20)}}-

/// admonition | Note
    type: subtle-note

- You can select which resources to compare either before or after clicking **Compare**.
- If you select more than two resources before clicking **Compare**, only the first two will be compared.

///

### Comparison of node configurations

For the [TopoNode][topoNode-crd] resource data grid, in addition to **Compare**, a **Node configuration diff** option is available in the **Table settings &amp; actions** menu. Selecting this TopoNode-only option displays the node configurations of the selected resources side by side.

-{{image(url="../graphics/data-grids-node-config-diff.png", title="Node configuration comparison", shadow=true, padding=20)}}-

[topoNode-crd]: https://crd.eda.dev/toponodes.core.eda.nokia.com/v1