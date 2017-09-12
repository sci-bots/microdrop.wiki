<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [See also](#see-also)
- [Installing MicroDrop](#installing-microdrop)
- [Shortcuts](#shortcuts)
- [Plugins](#plugins)
  - [Included plugins](#included-plugins)
  - [Enable plugin(s) through MicroDrop GUI](#enable-plugins-through-microdrop-gui)
  - [Install plugins through MicroDrop GUI](#install-plugins-through-microdrop-gui)
- [User guide](#user-guide)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## See also ##

 - [[Install MicroDrop]] (detailed installation instructions)
 - [[Uninstall MicroDrop]] (uninstall instructions)

## Installing MicroDrop ##

The latest MicroDrop release is available [here][latest] (see
[what's new](ChangeLog) in this version).

For **detailed installation instructions** see the [[Install MicroDrop]] page.

**Note: if you have previously installed MicroDrop, you should [[uninstall
it|Uninstall MicroDrop]] before installing the latest version.**

Once the installation has finished, you can **launch MicroDrop from the Windows
Start Menu or from the Desktop shortcut**.

 <img align="right" src="https://github.com/wheeler-microfluidics/microdrop/wiki/images/microdrop-shortcuts.png" />

## Shortcuts ##

The following shortcuts are available:

 - **Documentation**: Open [online MicroDrop documentation][readthedocs].
 - **GitHub project**: Open MicroDrop [GitHub project page][github].
 - **MicroDrop Profile Manager**: Launch [[MicroDrop profile manager]]
 - **MicroDrop environment prompt**: Launch Windows command prompt with
   MicroDrop Conda environment activated.
 - **MicroDrop**: Launch MicroDrop if only one **profile** is available
   *(default)*.  Otherwise, launch [[MicroDrop profile Manager]] to select
   **profile** to launch.
     * **Tip**: Right-click on shortcut to **pin** to **taskbar** for easy
       access.

## Plugins ##

The MicroDrop installer includes several plugins.

Additional plugins may be installed through the [MicroDrop user
interface](#install-plugins-through-microdrop-gui).

### Included plugins ###

The following plugins are included with the MicroDrop installer:

 - [`microdrop.dmf-device-ui-plugin`][dmf_device_ui_plugin]
     * Displays interactive DMF chip geometry.
     * Optional augmented reality interface, where device drawing is overlaid
       on live webcam video feed.
 - [`microdrop.dropbot-plugin`][dropbot_plugin]
     * Control actuation parameters for the [DropBot][dropbot] open-source
       Digital Microfluidic (DMF) automation system.
 - [`microdrop.droplet-planning-plugin`][droplet_planning_plugin]
     * Click and drag mouse over series of electrodes to create a route.
     * Hold <kbd>Alt</kbd>, click on source electrode, and drag to target
       electrode to automatically route between electrodes.
     * Finish route at starting point to form a cycle that may be repeated
       (i.e., mixing) either:
         - A set number of repetitions
         - A time duration
 - [`microdrop.step-label-plugin`][step_label_plugin]
     * Optionally add text label to any step in protocol.
     * Most recent and next upcoming labelled steps are indicated while running
       protocol.
 - [`microdrop.user-prompt-plugin`][user_prompt_plugin]
     * Add (optional) user prompt for each step in protocol (e.g., "Confirm
       sample is loaded.")
     * Protocol execution is paused until user confirms **OK** to proceed.
     * If user selects `Cancel`, protocol is stopped.

### Enable plugin(s) through MicroDrop GUI ###

 1. Select **"File/Manage Plugins..."** from the menu.
 2. Click the **"Enable"** button next to a plugin to enable it.

    ![Enable MicroDrop plugins][enable-plugins]

**All plugins that are enabled when MicroDrop closes will be re-enabled the
next time MicroDrop is launched.**

### Install plugins through MicroDrop GUI ###

 1. Select **"File/Manage Plugins..."** from the menu.
 2. Click the **"Download plugin..."** button.
 3. Select one or more plugins from the and click **"OK"**.
 4. A few seconds later you should see a series of message boxes telling you
    that the plugins were installed successfully.
 5. The program will then shut itself down and you will need to restart it to
    finish the plugin installation.

    ![Install MicroDrop plugins][install-plugins]

## User guide ##

If you've made it this far, you should have a working MicroDrop installation.
For further details on how to use the software, please check out the [User
guide](https://github.com/wheeler-microfluidics/microdrop/wiki/User-guide).

[github]: https://github.com/wheeler-microfluidics/microdrop/
[readthedocs]: http://microdrop.readthedocs.io/
[install-plugins]: https://github.com/wheeler-microfluidics/microdrop/wiki/images/plugins-install.gif
[enable-plugins]: https://github.com/wheeler-microfluidics/microdrop/wiki/images/plugins-enable.gif
[latest]: https://github.com/wheeler-microfluidics/microdrop/releases/latest
[dropbot]: http://microfluidics.utoronto.ca/dropbot/
[dmf_device_ui_plugin]: https://github.com/wheeler-microfluidics/dmf_device_ui_plugin
[dropbot_plugin]: https://github.com/sci-bots/microdrop.dropbot-plugin/wiki
[droplet_planning_plugin]: https://github.com/wheeler-microfluidics/droplet_planning_plugin
[metadata_plugin]: https://github.com/wheeler-microfluidics/metadata_plugin
[step_label_plugin]: https://github.com/wheeler-microfluidics/step_label_plugin
[user_prompt_plugin]: https://github.com/wheeler-microfluidics/user_prompt_plugin
