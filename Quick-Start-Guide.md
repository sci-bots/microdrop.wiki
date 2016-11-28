<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing MicroDrop](#installing-microdrop)
- [Shortcuts](#shortcuts)
- [Installing plugins](#installing-plugins)
  - [Featured plugins](#featured-plugins)
  - [Install plugins through MicroDrop GUI](#install-plugins-through-microdrop-gui)
- [User guide](#user-guide)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Installing MicroDrop ##

The latest MicroDrop release is available [here](https://github.com/wheeler-microfluidics/microdrop/releases/latest) (see [what's new](ChangeLog) in this version).

Note that if you have previously installed MicroDrop, you should uninstall it before installing the latest version. By default, every time you launch the application, it will check for updates online.

If you are using Windows 8 or 10, you  may see a SmartScreen message because the installer file is not signed. Just click on the "More info" link and the "Run anyway" button to bypass this warning.

![wikilink](https://github.com/wheeler-microfluidics/microdrop/wiki/images/smart-screen.png)

When the installer asks about installing for "Just Me (recommended)" or "All Users (requires admin privileges)", choose "Just me (recommended)". Installing with the "All Users" option can cause problems when updating and installing plugins.

Once the installation has finished, you can launch MicroDrop from the Windows Start Menu or from the Desktop shortcut.

 <img align="right" src="https://github.com/wheeler-microfluidics/microdrop/wiki/images/microdrop-shortcuts.png" />

## Shortcuts ##

The following shortcuts are available:

 - **Documentation**: Open [online MicroDrop documentation][readthedocs].
 - **GitHub project**: Open MicroDrop [GitHub project page][github].
 - **MicroDrop Profile Manager**: Launch [[MicroDrop profile manager|MicroDrop Profile Manager]]
 - **MicroDrop environment prompt**: Launch Windows command prompt with
   MicroDrop Conda environment activated.
 - **MicroDrop**: Launch MicroDrop if only one **profile** is available
   *(default)*.  Otherwise, launch [[MicroDrop Profile Manager|MicroDrop Profile Manager]] to select
   **profile** to launch.
     * **Tip**: Right-click on shortcut to **pin** to **taskbar** for easy
       access.

## Installing plugins ##

Before you can actually use the MicroDrop software, you will need to install plugins. Plugins can be installed through the [MicroDrop user interface](#install-plugins-through-microdrop-gui) (easy) or through the [[MicroDrop plugin manager|MicroDrop plugin manager]] command-line tool (advanced).

### Featured plugins ###

 - [`device_quality_control_plugin`][device_quality_control_plugin]:
     * Perform impedance scan across all channels on microfluidics chip.
     * Can be used to identify suspected broken electrode traces.
     * **Requires `dmf_control_board_plugin`**.
 - [`dmf_control_board_plugin`][dmf_control_board_plugin]
     * Control actuation parameters for the [DropBot][dropbot] open-source Digital
       Microfluidic (DMF) automation system.
 - [`dmf_device_ui_plugin`][dmf_device_ui_plugin]
     * Displays interactive DMF chip geometry.
     * Optional augmented reality interface, where device drawing is overlaid
       on live webcam video feed.
 - [`droplet_planning_plugin`][droplet_planning_plugin]
     * Click and drag mouse over series of electrodes to create a route.
     * Hold <kbd>Alt</kbd>, click on source electrode, and drag to target
       electrode to automatically route between electrodes.
     * Finish route at starting point to form a cycle that may be repeated
       (i.e., mixing) either:
         - A set number of repetitions
         - A time duration
 - [`step_label_plugin`][step_label_plugin]
     * Optionally add text label to any step in protocol.
     * Most recent and next upcoming labelled steps are indicated while running
       protocol.
 - [`user_prompt_plugin`][user_prompt_plugin]
     * Add (optional) user prompt for each step in protocol (e.g., "Confirm
       sample is loaded.")
     * Protocol execution is paused until user confirms **OK** to proceed.
     * If user selects `Cancel`, protocol is stopped.

### Install plugins through MicroDrop GUI ###

 1.  Select "File/Manage Plugins..." from the menu.
 2.  Click the "Download plugin..." button.
 3.  Select one or more plugins from the and click "OK".
 4. A few seconds later you should see a series of message boxes telling you that
    the plugins were installed successfully. Plugins are stored in the MicroDrop
    **profile** directory (`<Documents>\MicroDrop` by default) in a "plugins" sub-folder
    (i.e., `<Documents>\MicroDrop\plugins`).
 5. The program will then shut itself down and you will need to restart it to finish the plugin installation.

    ![Install MicroDrop plugins][install-plugins]

## User guide ##

If you've made it this far, you should have a working MicroDrop installation. For further details on how to use the software, please check out the [User Guide](https://github.com/wheeler-microfluidics/microdrop/wiki/User-Guide).

[github]: https://github.com/wheeler-microfluidics/microdrop/
[readthedocs]: http://microdrop.readthedocs.io/
[install-plugins]: https://github.com/wheeler-microfluidics/microdrop/wiki/images/plugins-install.gif
[dropbot]: http://microfluidics.utoronto.ca/dropbot/
[device_quality_control_plugin]: https://github.com/wheeler-microfluidics/device-quality-control-plugin
[dmf_control_board_plugin]: https://github.com/wheeler-microfluidics/dmf_control_board_plugin
[dmf_device_ui_plugin]: https://github.com/wheeler-microfluidics/dmf_device_ui_plugin
[droplet_planning_plugin]: https://github.com/wheeler-microfluidics/droplet_planning_plugin
[metadata_plugin]: https://github.com/wheeler-microfluidics/metadata_plugin
[step_label_plugin]: https://github.com/wheeler-microfluidics/step_label_plugin
[user_prompt_plugin]: https://github.com/wheeler-microfluidics/user_prompt_plugin