<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing MicroDrop](#installing-microdrop)
- [Installing the control board plugin](#installing-the-control-board-plugin)
- [Installing the device driver](#installing-the-device-driver)
- [Loading a DMF device file](#loading-a-dmf-device-file)
- [Importing a new DMF device](#importing-a-new-dmf-device)
- [Starting an experiment](#starting-an-experiment)
- [Realtime mode](#realtime-mode)
- [Creating and running protocols](#creating-and-running-protocols)
- [Shut Down](#shut-down)
- [Feedback](#feedback)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Installing MicroDrop ##

The latest MicroDrop release is available [here](https://github.com/wheeler-microfluidics/microdrop/releases/latest) (see [what's new](ChangeLog) in this version).

Note that if you have previously installed MicroDrop, you should uninstall it before installing the latest version. By default, every time you launch the application, it will check for updates online.

If you are using Windows 8 or 10, you  may see a SmartScreen message because the installer file is not signed. Just click on the "More info" link and the "Run anyway" button to bypass this warning.

![wikilink](https://github.com/wheeler-microfluidics/microdrop/wiki/images/smart-screen.png)

When the installer asks about installing for "Just Me (recommended)" or "All Users (requires admin privileges)", choose "Just me (recommended)". Installing with the "All Users" option can cause problems when updating and installing plugins.

Once the installation has finished, you can launch MicroDrop from the Windows Start Menu or from Desktop shortcut.

 <img align="right" src="https://github.com/wheeler-microfluidics/microdrop/wiki/images/microdrop-shortcuts.png" />

## **Shortcuts** ##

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

We currently support the [dmf_control_board plugin](http://microfluidics.utoronto.ca/trac/dropbot/wiki/ControlBoard#Software) (used for the [DropBot][dropbot]) and have recently added support for the [OpenDrop](http://www.gaudi.ch/GaudiLabs/?page_id=392) (note that you need to be connected to the internet for this next step).

1.  Select "File/Manage Plugins" from the menu.
2.  Click the "Download plugin" button.
3.  Select "dmf_control_board" or "open_drop" from the list and
    click "OK".

A few seconds later you should see a message box telling you that the plugin was installed successfully. Plugins are stored in a folder called "MicroDrop/plugins" which will be automatically created in your "My Documents" folder. The program will then shut itself down and you will need to restart it to finish the plugin installation.

If you haven't flashed the firmware onto your system, you may need to do so before you can connect to it through MicroDrop. Here are links to instructions for the [DropBot](http://microfluidics.utoronto.ca/trac/dropbot/wiki/TroubleshootingGuide#FlashingnewfirmwareontotheArduino) and [OpenDrop](https://pypi.python.org/pypi/open-drop/).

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
 - [**`droplet_planning_plugin`**][droplet_planning_plugin]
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

 1. Install plugins:

     ![Install MicroDrop plugins][install-plugins]

 2. Relaunch MicroDrop.

## Installing the device driver ##

The first time you plug in the Arduino, Windows will try to find the driver automatically. If it fails, you may have to [[install the driver manually|Installing Arduino Driver]].

## Loading a DMF device file ##

To load an example device, download [this file](https://github.com/wheeler-microfluidics/microdrop/wiki/files/device)
somewhere on your computer (or here's the device file for the [OpenDrop v1.0](http://microfluidics.utoronto.ca/dropbot/media/OpenDrop/opendrop%20v1.0.dev)). Then from the MicroDrop menu, choose "File/Device/Load" and select
the "device" file that you just downloaded. Once you've loaded a device for the first time, a copy of it will be stored in the "MicroDrop/devices" folder (located in "My Documents" or in the root of the portable distribution).

## Importing a new DMF device ##

New device designs can be imported into MicroDrop from [svg](http://en.wikipedia.org/wiki/Scalable_Vector_Graphics) files. To convert from dxf to svg, you can use the freely available [Inkscape](http://inkscape.org/). The first time that you start Inkscape, open the menu item "File/Inkscape Preferences...". Then click on "SVG output" and make sure that "Allow relative coordinates" is unchecked and that "Force repeat commands" is checked (as shown in the
image below).

![wikilink](https://github.com/wheeler-microfluidics/microdrop/wiki/images/inkscape_prefs.png)

Before converting a device mask to an svg file, you should apply some modifications. These can be performed in either AutoCAD or in Inkscape:

1.  Delete all devices except for the desired one.
2.  Delete contact pads, borders, and any other closed paths that are
    not electrodes. Make sure to remove any hatching. Wire traces and
    text are ok (they will be ignored).
3.  Rotate the mask appropriately.

The following steps should be performed in Inkscape:

1.  MicroDrop does not support circles or arcs. You can convert curved paths to straight-line approximations by selecting "Extensions/Modify Paths/Flatten Bezier" from the menu. A lower flatness will produce a better approximation but a larger device file.
2.  Set the colour of the electrodes. This is the colour that will be used to display electrodes in their "off" state within the MicroDrop interface. Avoid red and white if possible, since red is used to represent electrodes with no assigned channel and white is used for actuated electrodes.
3.  Make sure that there are no groups.
4.  Save the file as an svg.

Now from the MicroDrop application:

1.  Choose "File/device/import" from the menu and select your svg file.
2.  Right click any electrode and edit the electrode area (mm2).
3.  Right click and edit electrode channels according to the [90-pin](https://github.com/wheeler-microfluidics/microdrop/wiki/files/90-pin-map.pdf) or [120-pin](https://github.com/wheeler-microfluidics/microdrop/wiki/files/120-pin-map-v1.1.pdf) mappings. Assigned electrodes will change from red to your chosen color. Note: The number assignments of the 90/120 pin formats are very different
4.  "File/device/save" your design.

## Starting an experiment ##

1.  Turn on Amplifier **(make sure that the amplifier is off before you launch MicroDrop, otherwise [you may cause damage to the system](http://microfluidics.utoronto.ca/dropbot/2015/01/14/always-make-sure-that-the-amplifier-is-off-when-you-launch-microdrop/))**.
2.  Insert device with the correct orientation.
3.  Load your device in MicroDrop.
4.  Turn on webcam lighting (if applicable).
5.  If using video, right click device and choose "Register device" from the menu. Click sequentially on the device map and image (4 points each) and click "Ok".

## Realtime mode ##

1.  Set actuation parameters (Voltage (rms), frequency etc.) WARNING: Be sure to keep your voltage set under \~200 Vrms.
2.  Click on the real time mode check-button.
3.  Click electrodes to turn on, and again to turn off (white electrodes
    are live).

## Creating and running protocols ##

1.  Uncheck the real time mode check-button.
2.  Click on electrodes you wish to charge.
3.  Click the forward arrow to goto (or add) the next step -
    alternatively press 'd'.
4.  Repeat steps 2-3 until your protocol steps have all been entered.
5.  Assign voltages, frequencies and minimum durations to all steps.
    This can be individually by scrolling through each step, directly in
    the list menu or in bulk by selecting two or more steps
    (shift-click), right clicking on any voltage/freq in the list menu
    --&gt; "set voltage/frequency/duration to...".
6.  Go to your first step by clicking on the left arrow line button -
    alternatively press 'a'.
7.  Choose "File/Protocol/Save".
8.  Press the play button to run protocol.

## Shut Down ##

1.  Turn off Amplifier.
2.  Remove device.
3.  Close the MicroDrop program.

## Feedback ##

1.  To calibrate for the dielectric layer, actuate one or more
    electrodes that are completely covered with your fluid, then right
    click and select "Measure capacitance of liquid".
2.  To calibrate for the filler fluid, actuate one or more electrodes
    that are completely covered by the filler fluid (e.g., oil or air),
    then right click and select "Measure capacitance of filler media".
3.  Feedback can be turned on/off for each step by checking/unchecking
    the "Feedback enabled" button in the list menu.
4.  Feedback options can be accessed for each step from
    "Tools/Feedback options".
5.  With feedback on, the program will run your step until either the
    feedback parameters have been satisfied (under options) AND the
    duration that is set for each step have been met. If the maximum
    number of repeats (under options) is exceeded, the protocol
    will fail.

[github]: https://github.com/wheeler-microfluidics/microdrop/
[readthedocs]: http://microdrop.readthedocs.io/
[install-plugins]: https://github.com/wheeler-microfluidics/microdrop/wiki/images/plugins-install.gif
[dropbot]: http://microfluidics.utoronto.ca/dropbot/
[device_quality_control_plugin]: https://github.com/wheeler-microfluidics/device-quality-control-plugin
[dmf_control_board_plugin]: https://github.com/wheeler-microfluidics/dmf_control_board_plugin
[dmf_device_ui_plugin]: https://github.com/wheeler-microfluidics/dmf_device_ui_plugin
[metadata_plugin]: https://github.com/wheeler-microfluidics/metadata_plugin
[step_label_plugin]: https://github.com/wheeler-microfluidics/step_label_plugin
[user_prompt_plugin]: https://github.com/wheeler-microfluidics/user_prompt_plugin