# Title bar

The following elements are available at the upper right of every page within the Nokia EDA UI.

## Search bar

<!-- EDA-577: Top bar omni search -->

The search bar can help you access the following items within EDA:

- pages: jumps to pages within EDA, such as, Home, Alarms, Transactions
- resources: jumps to resource lists, such as, Nodes, Interfaces, Fabrics
- workflows: jumps to the Run page of a workflow
- EQL query: when you begin a search with a period you can search using EQL terms, which results in EQL query results

The search bar is accessible using the **/** hotkey. Pressing **Enter** selects and navigates to the top result.

## Namespace selector

The namespace drop-down specifies the namespace you are working in. The Nokia EDA UI includes the selected namespace in API server requests.

If you have selected **All namespaces**, data grids contain data from all namespaces. You must have permissions defined in a cluster role to access data in this view.

**Related information**  

- [Namespaces](../namespaces.md)

## Transactions basket

Click the **Transactions** basket icon to open the Transactions drop-down panel.

-{{image(url="../graphics/btn-transactions.png", title="Transactions button", shadow=true, padding=20)}}-

The Transactions drop-down panel displays recent transactions from the current user, and a basket area for staging one or more resource changes for a new transaction.

**Related information**  

- [Transactions](../transactions.md)

## Workflows <span id="btn-workflows"></span>

A workflow is a series of steps required to perform a task or process, such as performing a ping or performing a route lookup.

The **Workflows** button allows you to interact with workflows from anywhere in the Nokia EDA UI.

-{{image(url="../graphics/btn-workflow.png", title="Workflows button", shadow=true, padding=20)}}-

When you click the **Workflows** button, the 10 most recent workflows that you executed are displayed, along with any related notifications, such as if a workflow has completed or is waiting for input. From here, you can:

- click one of the workflow executions to take you to its Summary page.
- click the **List** button to take you to the Workflow Executions page.

**Related information**  

- [Workflows](../workflows.md)
- [Workflow Executions page](../workflows.md#workflow-runs)
- [Workflow Summary page](../workflows.md#workflow-summary-page)

## EDASH

**EDASH**, or EDA shell, is a secure shell console from where you can use the EDA CLI tools.

-{{image(url="../graphics/edash-icon.png", title="EDASH icon", shadow=true, padding=20)}}-

From the **EDASH** console, you can open an SSH connection to a node and use CLI tools.

## Ask EDA

**Ask EDA** is the EDA chat interface. You can click the Ask EDA icon from anywhere in the Nokia EDA to open a chat window.

-{{image(url="../graphics/ask-eda-icon.png", title="Ask EDA icon", shadow=true, padding=20)}}-

From the **Ask EDA** chat interface, you can make natural-language queries, enter CLI **show** commands, perform root-cause analysis of alarms and transactions, create charts, and so forth.

**Related information**  

- [Ask EDA](../ask-eda.md)

## User settings <span id="btn_user-settings"></span>

Opening the **User** drop-down panel displays information and available actions for the currently logged-in user.

-{{image(url="../graphics/btn-user.png", title="User settings button", shadow=true, padding=20)}}-

- **User information**: displays the following user and login information:
    - name of the currently logged-in user
    - role of the user
    - date and time of the last successful login
- **Appearance theme**: click to select a display theme from among the following:
    - Follow system theme: ignore the Nokia EDA theme settings, and instead adopt a light or dark theme based on your system settings.
    - Light: primarily displays dark text on a light background
    - Dark: primarily displays light text on a dark background
    - Enhanced dark: like Dark, but employs even darker background shading
- **Language**: click to select the display language of the Nokia EDA UI.
- **High contrast charts**: controls the color selection for chart segments; enabling high-contrast charts makes Nokia EDA charts easier to read for colorblind users.
- **Relative timestamps**: click to change the display format of timestamps in the Nokia EDA UI; enabling relative timestamps causes timestamps to display as short phrases rather than exact dates and times, for example, `19 minutes ago`.
- **Change password**: click to change the password for the current user. You must re-authenticate before you can complete the password change.
- **Sign put**: click to sign out of the Nokia EDA application.

## Help <span id="btn_help"></span>

Click to access the following available information:

- API documentation: opens the API documentation page.

/// admonition | Note
    type: subtle-note
From the API documentation page, you can download the API documentation as a zip file.
///

- Hotkeys: opens a form displaying the keyboard hotkeys available for action.

/// admonition | Note
    type: subtle-note
You can also see the list of hotkeys by pressing "Shift-?" on your keyboard.
///

- Release information: opens a form displaying the Nokia EDA release number and version.
