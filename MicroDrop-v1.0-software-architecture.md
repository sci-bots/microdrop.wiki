<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Core plugins](#core-plugins)
- [Featured plugin: `dmf_control_board`](#featured-plugin-dmf_control_board)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

**See also: [MicroDrop v2.0 software architecture](MicroDrop-v2.0-Software-Architecture)**


**Key characteristics**:

 - All code written in Python (version 2.7).
 - Single process executing GTK 2.0 main run loop.
 - All functionality added to main run loop through **plugins**.
     * **Core plugins** are included in [`microdrop` package][v1.0].
     * **User plugins** may optionally be installed to, for example, control
       hardware.
 - Each **plugin**:
     * is implemented as a **Python class**
     * **optionally** implements one or more **callback methods** corresponding
       to **signals** that may be emitted by any plugin
     * **optionally** specifies a set of **application fields** to persist
       across application launches (e.g., application window [width and
       height][1]).
     * **optionally** specifies a set of **step fields** to save for each
       step in a [protocol](Protocol) (e.g., actuation [voltage][2] and
       [frequency][3]).
 - **Note: All plugin callbacks are executed within the main run loop process.**

**TODO  Add description (or link to description) to each core plugin; e.g.,
implemented methods**

# Core plugins #

The following core plugins are included as part of the
[`microdrop>=1.0,<2.0`][v1.0] Python package:

 - [`App`][App]
 - [`ConfigController`][ConfigController]
 - [`DmfDeviceController`][DmfDeviceController]
 - [`ExperimentLogController`][ExperimentLogController]
 - [`MainWindowController`][MainWindowController]
 - [`PluginManagerController`][PluginManagerController]
 - [`ProtocolController`][ProtocolController]
 - [`ProtocolGridController`][ProtocolGridController]

# Featured plugin: `dmf_control_board` #

While the core [`DmfDeviceController`][DmfDeviceController] plugin keeps track
of which electrode actuation channels are on/off during each protocol step,
none of the core plugins interface with **actuation control hardware**.

The [`dmf_control_board` plugin][4] controls actuation parameters for the
[DropBot][dropbot] open-source Digital Microfluidic (DMF) control system
(described in detail in "[Fobel et al., Appl. Phys. Lett. 102, 193513 (2013);
doi: 10.1063/1.4807118][dropbot-paper]").

While not included as a core plugin in the [`microdrop>=1.0,<2.0`][v1.0] Python
package, the [`dmf_control_board` plugin][4] may be installed using [MicroDrop
GUI](Quick-Start-Guide#install-plugins-through-microdrop-gui).


[v1.0]: https://github.com/wheeler-microfluidics/microdrop/tree/release-v1.0
[App]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/app.py#L91
[ConfigController]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/gui/config_controller.py#L36
[DmfDeviceController]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/gui/dmf_device_controller.py#L61
[ExperimentLogController]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/gui/experiment_log_controller.py#L79
[MainWindowController]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/gui/main_window_controller.py#49
[PluginManagerController]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/gui/plugin_manager_controller.py#L151
[ProtocolController]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/gui/protocol_controller.py#L43
[ProtocolGridController]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/gui/protocol_grid_controller.py#L157
[1]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/app.py#L112-L113
[2]: https://github.com/wheeler-microfluidics/dmf_control_board_plugin/blob/release-v1.0/__init__.py#L251-L253
[3]: https://github.com/wheeler-microfluidics/dmf_control_board_plugin/blob/release-v1.0/__init__.py#L256-L258
[4]: https://github.com/wheeler-microfluidics/dmf_control_board_plugin/tree/release-v1.0
[dropbot]: http://microfluidics.utoronto.ca/dropbot/
[dropbot-paper]: http://dx.doi.org/10.1063/1.4807118
