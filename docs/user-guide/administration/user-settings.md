# User settings

## Restoring a user's settings to default

The `edactl aaa user settings clear` command restores a user's persistent settings in EDA to the default settings. This command is useful in scenarios where a user inadvertently writes an incompatible or errored change to their persistent settings, resulting in the browser going into a perpetual error loop.

The command does not impact dashboards and other user-generated content, but does impact settings for grid layouts, dark mode settings, and so forth.
