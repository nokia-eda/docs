# Transactions

Transactions form the foundation of Nokia Event-Driven Automation (EDA) configuration deployment and revision control. They apply configuration changes atomically, network-wide.

At a very high-level, Nokia EDA transactions perform the following functions:

- Generate configuration from abstractions
- Deploy configuration changes, network-wide
- Commit to Git for revision control

Every action that leads to a network configuration change - modifying a resource, installing a Nokia EDA application, upgrading a network operating system - is processed as a transaction.

Within Nokia EDA, ConfigEngine is the main service behind transactions. Its job is to compute the complete set of resources that must be modified, deleted, or created as part of the transaction; ensure all dependencies and outputs are captured; and then transact the updates.

Changes within a transaction must succeed or fail together. If the change is not deployable on any of the target nodes, the whole transaction fails and the changes are reverted from all nodes.

### Pipelines and transactions

<!-- EDA 4535 Pipline results in UI -->

A transaction may trigger one or more pipelines when its changed resources match a `PipelineDefinition`.

Pipelines run automated pre-commit and post-commit work around the transaction commit. Pre-commit pipeline jobs run first; the transaction is committed only if those jobs succeed, and post-commit jobs run afterward.

Pipelines are optional for a transaction: if no pipeline definition matches the resources in the transaction, the transaction proceeds normally.

Users may skip the pipeline by using the **Commit without pipeline** action.

For more information about pipelines, see [Pipelines](pipelines.md).

### Commits

When you commit, the complete transaction succeeds or fails as a unit. If any part of the transaction fails, the whole transaction is rolled back.

Whether the transaction succeeds or fails, you can view the detailed results of the transaction including the node configuration diffs. For a failed transaction, you can review the errors to revise the configuration changes in support of another attempt.

Only successful commits are stored in Git for revision control. This means you cannot commit changes that the network cannot apply, and every commit to Git is a point-in-time of the network's configuration history.

### Dry runs

Nokia EDA allows you to perform a dry run of any transaction. A dry run can reveal anticipated configuration issues if the transaction were to proceed normally, and allow you to troubleshoot any errors before committing the transaction on actual resources.

In a dry run, the system does not send any of the configuration changes to the managed nodes. However, it executes the transaction against Nokia EDA's stored information about each participating resource and validates the results against the managed nodes' YANG schema.

After the dry run is complete, transaction details and diffs are available just as with a normal commit.

### Transaction results

Nokia EDA provides the following summary information for completed transactions:

- **Input resources** are resources created, updated, or deleted by the user.
- **Intents run** are configuration intent scripts executed during the transaction.
- **Output resources** are resources derived from the intents run.
- **Changed resources** are input and output resources that are changed, compared to the previous committed transaction.
- **Nodes affected** are nodes which are impacted by this transaction. This includes node configuration changes, node version changes, or changes to the associated `TopoNode` resource in Nokia EDA.

Diffs for changed resources, and node configurations of affected nodes are available in the transaction.

Failed transactions may include the following error types:

- **Intent errors** - Errors returned by an intent script.
- **Node config errors** - Error in YANG schema validation or errors returned by the node when pushing configuration.
- **General errors** - Errors related to the Nokia EDA environment.

/// admonition | Note
    type: subtle-note
Output resources often include internal Nokia EDA resources that are not user-facing. For example, a Nokia EDA configuration intent may create a "state" resource that initializes the process for reporting operational status.
///

/// admonition | Note
    type: subtle-note
`NodeConfig` is a special resource in Nokia EDA that is not published to EDB or Kubernetes, but that you will often see in transaction results. `NodeConfig` functions as an internal configlet that intent scripts create to contribute specific sections of node configuration. Nokia EDA combines all the `NodeConfig` resources into a complete node configuration. This is why you will see both 'NodeConfig' and 'Node configuration' in the transaction diffs.
///

#### Retention period

Whenever you create, update, or delete a resource in Nokia EDA, a number of scripts associated with that resource run. These scripts are called "intents". Any intent that is run with the same set of inputs will always result in the same set of outputs. Therefore, Nokia EDA does not need to persistently store anything that can be derived or computed. Nokia EDA persistently stores intent scripts, input resources, and pool allocations in Git. Other data (e.g. failed transactions, dry run transactions, output resources, node configuration diffs, etc.) is stored in-memory for a limited time.

There are three named detail levels, which indicate the available data for any given transaction:

- **Detailed** includes full transaction results.
- **Standard** does not include the changed resources list, changed resource diffs, and node configuration diffs.
- **Basic** includes only data committed to Git.

Transactions created from the Nokia EDA GUI include **detailed** results by default. Transactions created with the Nokia EDA API or Kubernetes interfaces include **standard** results by default.

After a certain number of transactions, Nokia EDA reduces older transactions to the **basic** level. Failed and dry run transactions are purged from this history during this clean-up.

- Details are retained for each user's 25 most recent transactions. Reduce details from any older transactions.
- When more than 10,000 resource diffs are in memory, reduce details from the oldest transactions until there are fewer than 10,000 resource diffs.

### Revert

The **Revert** action reverses the changes from a specific transaction. On revert, Nokia EDA creates a new additive commit that sets the input resource changes from a specific transaction back to their previously committed value.

If any change in the revert operation conflicts with the latest resource values, EDA will detect this and fail the transaction. This prevents a revert operation from undoing changes to the resource that were committed more recently than the transaction being reverted.

/// admonition | Access control
    type: subtle-note
To revert a transaction, a user must have Read-Write permission for all input resources in the transaction.
///

### Restore

The **Restore** action selects a specific past commit and resets all Nokia EDA resources, apps, and allocations to their state at the time of the specified commit. To do this, it may undo the changes from multiple transactions.

/// admonition | Access control
    type: subtle-note
To perform restore, the user must have the `transaction/restore` core access item in a `ClusterRole`. Restore is a powerful action which should be limited to trusted administrators.
///

## Bundled transactions

For improved performance with high-frequency transactions, EDA may combine multiple transactions into a single commit as a **bundled transaction**. When this occurs, the original transactions' summaries include a `bundledTransactionId` value; referencing a new transaction ID where the commit occurred. The bundled transaction's summary includes `constituentTransactionIds`; a list of the original transaction IDs.

If a bundled transaction fails, it becomes **unbundled** and each constituent transaction is re-attempted individually.

Unbundling also may occur due to the matched pipeline definitions. If any triggered pipeline has a job that depends on commit, the transaction will be unbundled.

/// admonition | Note
    type: subtle-note
Only transactions from the same user may be bundled together. This is to maintain accurate user activity auditing.

Transactions created from the EDA UI are never bundled.
///

## Transactions in the Nokia EDA GUI

Several elements within the Nokia EDA GUI support the creation and management of transactions.

- When you make any change to a resource, Nokia EDA offers choices to:

    - **Commit**: immediately commit the configuration change (performing a transaction with just this change).

    - **Commit without pipeline**: Commit the change immediately, and do not run any matching pipelines that a regular commit would invoke.

    - Perform a **Dry run** of the change.

    - **Add to basket**: add the resource change to a set of resources stored in the **Transactions** basket. These can be included together in a transaction that you commit later.

    /// admonition | Note
        type: subtle-note
    **Commit without pipeline** might be warranted if you need to avoid the delays that a pipeline's pre-commit jobs might introduce. This option may bypass validation or other operational safeguards that are defined as part of pipelines.
    ///

    /// admonition | Note
        type: subtle-note
    EDA does not run pipelines during a Dry run.
    ///

- The basket icon at the top of the Nokia EDA UI indicates how many resource changes are pending. Clicking the icon opens the **Transactions** basket.

- Any resource that is in the basket will display a basket icon beside its name in a corresponding resource list. If a resource has been un-selected in the basket in order to exclude it from the transaction, this icon is not displayed beside the resource.

    -{{image(url="graphics/resource-with-basket.png", title="A resource list showing the basket icon", shadow=true, padding=20, scale=0.3)}}-

- The **Transactions** page displays a record of past transactions.

- The **Transaction summary** page displays details about one, selected transaction.

- The **Transaction status bar** displays at the top of any configured resource page, and allows you to view past states for the same resource that were associated with past commits.

### The Transactions basket

When one or more resource configuration changes have been added to the **Transactions** basket to be part of a transaction, and that transaction has not yet been committed, the basket icon is highlighted and displays a count of the resources selected for inclusion in the transaction.

-{{image(url="graphics/basket-one-item.png", title="The Transactions basket showing one pending resource change", shadow=true, padding=20)}}-

/// admonition | Note
    type: subtle-note
Adding a change to the basket does not mean it must be committed at the same time as all of the other changes already in the basket. You can decide before committing the transaction to include, or exclude, individual resources in the basket from the transaction. Any resources in the basket that are not committed now can be committed later as part of a different transaction.
///

You can open the **Transactions** basket by clicking the basket icon.

From the **Transactions** basket you can:

- review the changes in the basket
- add a commit message to the transaction
- perform a dry run transaction
<!-- EDA 4535 Pipline results in UI -->
- commit the transaction (with or without invoking any pipelines)
- create a merge request
- discard the changes in the basket
- view a list of recently completed transactions

You can also manage the individual resources within the **Transactions** basket. You can:

- from the actions menu, edit a resource
- from the actions menu, view the diffs for a changed resource
- from the actions menu, delete a resource (removing it from the basket)
- select or un-select any resource, so that it will be included in, or excluded from, the transaction

You also use the **Transactions** basket to view the **Transactions** page.

-{{image(url="graphics/basket-with-callouts.png", title="The Transactions basket", shadow=true, padding=20, scale=0.5)}}-

Table: Elements of the Transactions basket

<!-- EDA 4535 Pipline results in UI -->

|#|Description|
|---|-----------|
|1|**Clear basket** button: click to clear all resource configuration changes from the basket.|
|2|**Log** button: click to open the **Transactions Log**.|
|3|**Actions** menu for the basket. Click and select either of the following: <ul><li>**Import basket items** to import a set of resources and their configurations from a JSON file you have prepared beforehand.</li><li>**Export basket items** to export the contents of the basket to a JSON file.</li>|
|4|**Select/un-select all resources**: Click this to toggle between select and un-selecting all of the resources in the basket.|
|5|**Resource selectors**: Check or un-check the box beside a resource to include that resource in, or exclude it from, the transaction.|
|6|**More** button for a resource:<ul><li>click **Edit** to modify the set of changes you are requesting for this resource as part of the transaction</li><li>click **Diff** to open view the changes for this resource, in YAML format</li><li>click **Delete** to remove this resource and the planned changes from the basket</li>|
|7|**Delete items** button: click to remove only the selected resources from the basket.|
|8|Transaction options:<ul><li>**Dry run**: perform a dry run to evaluate the effects of the transaction before committing.</li><li>**Commit**: proceed with updating the selected resources as part of a transaction.</li><li>**Commit without pipeline**: proceed with updating the selected resources as part of a transaction, but do not run any matching configured pipelines and their pre- and post-commit jobs.</li><li>**Merge request**: create a merge request consisting of the selected resource configuration changes, and empty the basket. The merge request can be performed as a transaction later on the **Merge requests** page.</li></ul>|

/// admonition | Note
    type: subtle-note
When your transaction is in progress, and while pipelines are running, a blue dot pulses beside the basket icon. If the transaction is successful, the dot disappears. If the in-progress transaction or pipeline fails while the basket is closed, the blue dot becomes a red dot to notify the user.  A post-commit pipeline failure may still leave the transaction committed.
///

#### Adding resource changes to the basket

/// html | div.steps

1. Create, edit, or delete any resource in the Nokia EDA GUI.

2. Select the **Add to basket** action on the configuration form or delete prompt.

The configuration change for this resource is added as an item in the basket. The change is not applied until you commit.

#### Commit changes

Clicking **Commit** commits all of the currently selected resources in the basket as a single transaction.

Whether the transaction succeeds or fails, you can view the details for the transaction, and the diffs that resulted from it. For a failed transaction, you can edit each row within the transaction to revise the configuration changes in support of another attempt.

Closing the transaction basket dismisses the basket, but retains information about the most recent commit. If changes occur to the basket contents, any commit information is cleared and it is restored to the normal list view.

#### Dry-run changes

Clicking **Dry run** performs a [dry run transaction](#dry-runs) of all the currently selected resources in the basket.

After the dry run is complete, transaction details and diffs are available just as with a normal commit.

Closing the Transactions basket dismisses the form, but retains information about the most recent dry run. If changes occur to the basket contents, any dry run information is cleared and the form is restored to the normal list view.

#### Resolving conflicts

Each time the basket is opened, EDA checks if resource changes in the basket conflict with the latest resource values. This may occur if another user edits a resource after you added your change to the basket. In this case, a **Resolve conflicts** button is displayed. Clicking this button opens a "three-way merge" tool. This is the same tool used when resolving conflicts in merge requests, for see [Resolving conflicts](merge-requests.md#resolving-conflicts).

-{{image(url="graphics/basket-conflict.png", title="The **Transactions** basket showing a conflict and the **Resolve conflicts** button", shadow=true, padding=20, scale=0.5)}}-

#### Recent transactions

Click on the **Recent** tab to view a list of the most recent transactions from the current user. A more complete list of transactions is available from the [Transactions Log](#transactions-log).

### Transactions log

The **Transactions** log displays a list of past transactions and is visible to all authenticated users.

The following information displays in the transactions log:

|Column|Description|
|------|-----------|
|Transaction ID |A unique ID for the transaction assigned internally.|
|Transaction type|Whether the transaction was a dry run or commit. In a dry run, the system does not send any of the configuration changes to the managed nodes. However, it executes the transaction against Nokia EDA's stored information about each participating node, and validates the transaction against that data.|
|Status|Whether the transaction was successful, or failed.|
|Description|An optional description provided at the time the transaction is committed.|
|Created by|The originator of the transaction. This could be a specific user, or a Nokia EDA component such as "workflow" or "admin" or "kubernetes".|
|Completion Timestamp|The date and time the transaction was completed.|
|State|The state of the completed transaction.|
|Commit hash|A unique string that identifies this transaction in the Nokia EDA repository.|

/// admonition | Note
    type: subtle-note
The Transactions log retains the complete details of past transactions only for the most recent 25 transactions for each user. All successfully committed transactions are still retained in the list beyond that limit, but display only "Basic" details. Dry-run and failed transactions are not retained after the 25 limit. See [Transaction results](#retention-period) for more information.
///

#### Transaction row actions

For each row in the transactions Log, a set of actions is available from the **Table row actions** menu:

- **Details**, which opens the [Transaction Summary](#transaction-summary) page showing detailed information for one transaction.
- **Diffs**, which opens the changed resource and node configuration diffs for this transaction.
- **Revert**, [reverts](#revert) the changes in this transaction. A confirmation dialog displays before the Revert operation proceeds.
- **Restore**: [restores](#restore) all configurations to a specific transaction commit. A confirmation dialog displays before the Restore operation proceeds.
- **Add to Basket**: adds the transaction's input resources to the [Transactions basket](#the-transactions-basket). This allows you to retry the transaction (or a modified version of a previous transaction).
- **Export basket items**: exports the transaction's input resources to a JSON file. The basket includes an option to import the contents of such a file.

### Transaction Summary

While the **Transactions** log is a list of past transactions, the **Transaction summary** page shows detailed information about a single transaction.

-{{image(url="graphics/transaction-summary.png", title="The Transaction summary page", shadow=true, padding=20)}}-

This includes:

- The completion status, the name of the transaction, any description provided, and a timestamp for its completion.

- If there were errors, an Error summary panel showing the number of:
    - General errors: errors related to the EDA environment
    - Intent errors: errors returned by an intent script
    - Node configuration errors: errors in YANG schema validation or errors returned by the node when pushing configuration

- A Resource summary panel, showing the number of:
    - Input resources: resources created, updated or deleted by the user
    - Intents run: configuration scripts executed during the transaction
    - Output resources: resources derived from the intent run
    - Changed resources: input and output resources that are changed, compared to the previous committed transaction

You can enable the **Advanced** toggle at the top of the page to hide internal Nokia EDA resources from the results.

The advanced toggle is applicable to the **Diffs**, **Topology**, and resource lists in the **Details** view. It does not filter the counters in the **Resource summary** of the **Details** view.

<!-- EDA 4535 Pipline results in UI -->
When pipeline results are relevant, the summary also displays a **Navigate to pipeline** icon.

-{{image(url="graphics/summary-pipeline.png", title="The summary showing the pipeline icon", shadow=true, padding=20)}}-

Clicking this icon takes you to the pipeline runner summary. If a transaction failed due to a pipeline error, use this view to troubleshoot the issue.

#### Details

The errors and resources that are summarized at the top of the Summary page can be viewed in detail in the Transaction details panel. Different tabs display lists of input resources, changed resources, intents run, nodes affected, and errors.

The information displayed can be [Detailed, Standard, or Basic](#retention-period). When only Basic or Standard results are available, a banner at the top of the Transaction details page explains that this limitation is in effect.

#### Diffs

From the breadcrumb at the top of the Transaction Summary page you can select **Diffs** to view the **Transaction diffs** view. This view shows details of the specific configuration changes that were part of this transaction.

-{{image(url="graphics/transaction-diffs.png", title="The Transaction Diffs view", shadow=true, padding=20)}}-

Each changed CR and resulting node configuration change as part of this transaction is displayed, along with a diff view representing the new or changed lines in the respective configuration data. Lines shaded red were removed or changed; lines shaded green were added.

<!-- 3502 Inline diffs view -->

A pair of buttons at the top right of the **Transaction diffs** page allows you to switch between a side-by-side and inline view of the changes.

/// admonition | Note
    type: subtle-note
Output Resource diffs are only visible to users if they have read access to all Input CRs for the transaction.
///

/// admonition | Note
    type: subtle-note
Node configuration diffs are only visible to users if they have read access to the transaction nodeconfig diff API endpoint.
///

#### Topology

From the breadcrumb at the top of the **Transactions summary** page you can select **Topology** to view the set of resources affected by the transaction and their relationships.

Resources are displayed as nodes within the topology.

Links in the **Transaction** > **Topology** page represent resource relationships established by the intent runs where:

- endpoint A represents the resource which triggered the intent script
- endpoint B represents the resource that was updated or created by the intent script

Changed resources are shaded yellow in the topology.

If an intent error occurred during the transaction, the resource that triggered the intent script is shaded red.

-{{image(
    light_url="graphics/transaction-topology-light.webp",
    dark_url="graphics/transaction-topology-dark.webp",
    padding=20,shadow=true
)
}}-

/// admonition | Note
    type: subtle-note
The **Transaction** > **Topology** page only graphs `createUpdate` relationships. For example, when a fabric intent creates ISL resources, this is represented as links between the fabric resource and those ISL resources.

The **Transaction** > **Topology** page does not graph Read relationships. For example, when a fabric intent reads information from allocation pool resources, the links between the fabric resource and allocation pool resources are not illustrated in the **Transaction** > **Topology** page.
///

Some elements in the illustration represent a group of resources. Click the **+** at the upper right of such elements to expand the group and see the complete set of individual resources.

Additional information about any selected element or connection within the transaction topology is available from the **Information** panel.

### The Transaction status bar

Every committed resource configuration is associated with a particular transaction. As you alter the resource over time, it accumulates a permanent commit history representing all the versions of itself that were ever committed as part of the current and past transactions.

By default, viewing a resource in Nokia EDA shows the latest version of that resource. But you can view past versions of the same resource using the transaction status bar at the top of the page to view the resource's states in past commits.

-{{image(url="graphics/sc0473.png", title="The Transaction status bar", shadow=true, padding=20, scale=0.8)}}-

Table: Elements of the Transaction status bar

|#|Name|Function|
|:---:|----|--------|
|1|Version indicator|Shows whether the currently displayed configuration is the latest version, or some previous version.|
|2|Transaction selector|Displays a list of every transaction that includes a change to this resource's configuration. Select a past transaction to see a previous version of this resource.<br><br>**Note:** When you select a past transaction, the option to Revert is displayed as a button at the bottom of the page. Clicking **Revert** opens an editing window showing the modifications that reversion would make to the current version of the resource. You can then proceed with those changes, or alter them further. When the changes are correct, you can Dry run, Commit, or Add the changes to the current transaction, just like any other change to a resource.|
|3|Navigate to Transaction button|Click to view details about the transaction that is currently shown in the **Transaction selector** drop-down.|
|4|Diffs view button|Click to see a before-and-after comparison showing the specific changes that were applied by the resource as part of the selected transaction.|
