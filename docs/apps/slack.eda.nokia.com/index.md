# Slack Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [nokia/catalog/slack][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

Slack integration for EDA: Slack bot, `/eda` slash commands (built-in and CR-backed handlers), and interactive notifications.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`Bot`](resources/bot.md)
* [`SlashCommand`](resources/slashcommand.md)
* [`Notification`](resources/notification.md)

</div>
</div>
///

