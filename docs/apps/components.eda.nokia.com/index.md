# Components Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [nokia/catalog/components ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

This application provides functionality relating to hardware components for various Network Operating Systems. It discovers hardware components and their properties, publishing these in a normalized format, and performing any alarming as necessary.

/// admonition | Documentation coming soon!
    type: info

///

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* [`Chassis`](resources/chassis.md)
* [`Component`](resources/component.md)
* [`ControlModule`](resources/controlmodule.md)
* [`FabricModule`](resources/fabricmodule.md)
* [`Fan`](resources/fan.md)
* [`InterfaceModule`](resources/interfacemodule.md)
* [`Monitor`](resources/monitor.md)
* [`PowerSupply`](resources/powersupply.md)
* [`Reboot`](resources/reboot.md)
* [`ReplaceNode`](resources/replacenode.md)

</div>
</div>
///
