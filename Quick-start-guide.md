<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Getting up and running](#getting-up-and-running)
  - [1. Download and install the latest version of MicroDrop.](#1-download-and-install-the-latest-version-of-microdrop)
  - [See also](#see-also)
  - [2. Launch **`MicroDrop`** shortcut from Windows Start menu](#2-launch-microdrop-shortcut-from-windows-start-menu)
  - [3. (optional) Install plugin(s)](#3-optional-install-plugins)
    - [Included plugins](#included-plugins)
    - [Enable/disable plugin(s) through MicroDrop GUI](#enabledisable-plugins-through-microdrop-gui)
    - [Install plugins through MicroDrop GUI](#install-plugins-through-microdrop-gui)
- [Next steps](#next-steps)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Getting up and running #

**To start using MicroDrop:**

 1. Download and install the [latest version of MicroDrop][latest]. 
 2. Launch **`MicroDrop`** shortcut from Windows Start menu.
 3. (optional) Install plugin(s)

## 1. Download and install the latest version of MicroDrop. ##

The latest MicroDrop release is available [here][latest] (see
[what's new](ChangeLog) in this version). If you are using Windows 8 or 10, you may see a [SmartScreen message](https://en.wikipedia.org/wiki/Microsoft_SmartScreen) because the [installer file is not signed](http://www.davidegrayson.com/signing/#reqs).
Just click on the "More info" link and the "Run anyway" button to bypass this warning.
![wikilink](https://github.com/sci-bots/microdrop/wiki/images/smart-screen.png)

This version of **`MicroDrop`** installer doesn't automatically add a shortcut to the Windows Start Menu. You will need to manually create a shortcut by going into the folder where you installed **`MicroDrop`**, right-clicking on the **`MicroDrop`** application and clicking "Create Shortcut". The resulting shortcut can be moved to wherever you want to have **`MicroDrop`** easily accessible.

**Note: if you have previously installed MicroDrop, you should [[uninstall it|Uninstall MicroDrop]] before installing the latest version.**

## See also ##

 - [[Uninstall MicroDrop]] (uninstall instructions)

##  2. Launch **`MicroDrop`** shortcut from Windows Start menu ##

After installation, you can **launch MicroDrop** from:
 - the **Windows Start Menu**; or
 - the **Desktop shortcut**.

 <img align="right" src="https://github.com/sci-bots/microdrop/wiki/images/microdrop-shortcuts.png" />

The following shortcuts are available in the **Windows Start Menu**:

 - **MicroDrop**: Launch MicroDrop if only one **profile** is available
   *(default)*.  Otherwise, launch [[MicroDrop profile Manager]] to select
   **profile** to launch.
     * **Tip**: Right-click on shortcut to **pin** to **taskbar** for easy
       access.
 - **Documentation**: Open [online MicroDrop documentation][readthedocs].
 - **GitHub project**: Open MicroDrop [GitHub project page][github].
 - **MicroDrop Profile Manager**: Launch [[MicroDrop profile manager]]
 - **MicroDrop environment prompt**: Launch Windows command prompt with
   MicroDrop Conda environment activated.

##  3. (optional) Install plugin(s) ##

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

### Enable/disable plugin(s) through MicroDrop GUI ###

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

# Next steps #

If you've made it this far, you should have a working MicroDrop installation.

For further details on how to use the software, please check out the [[User guide]].

If you are using a **DropBot model `DB3-120`**, be sure to check out the
[**DropBot MicroDrop plugin documentation**][dropbot_plugin].

[github]: https://github.com/sci-bots/microdrop/
[readthedocs]: http://microdrop.readthedocs.io/
[install-plugins]: https://github.com/sci-bots/microdrop/wiki/images/plugins-install.gif
[enable-plugins]: https://github.com/sci-bots/microdrop/wiki/images/plugins-enable.gif
[latest]: https://github.com/sci-bots/microdrop-exe/releases/tag/v3.1.2
[dropbot]: http://microfluidics.utoronto.ca/dropbot/
[dmf_device_ui_plugin]: https://github.com/sci-bots/microdrop.dmf-device-ui-plugin
[dropbot_plugin]: https://github.com/sci-bots/microdrop.dropbot-plugin/wiki
[droplet_planning_plugin]: https://github.com/sci-bots/microdrop.droplet-planning-plugin
[step_label_plugin]: https://github.com/sci-bots/microdrop.step-label-plugin
[user_prompt_plugin]: https://github.com/sci-bots/microdrop.user-prompt-plugin
