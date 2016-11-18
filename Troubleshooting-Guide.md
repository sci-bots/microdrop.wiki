<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [**TODO** Update to use MicroDrop Profile Manager](#todo-update-to-use-microdrop-profile-manager)
- [Troubleshooting](#troubleshooting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# **TODO** Update to use MicroDrop Profile Manager #

------------------------------------------------------

Troubleshooting
===============

**Note:** *If you are having hardware-related problems, check out the
[DropBot TroubleshootingGuide](http://microfluidics.utoronto.ca/trac/dropbot/wiki/TroubleshootingGuide).*

1. MicroDrop fails to start after upgrading
-------------------------------------------

The most common cause of this problem is an incompatible plugin. The
easiest fix is to delete everything in your plugins directory (usually
located at `Documents\MicroDrop\plugins`), then restart the
application and reinstall the latest version of each plugin.

2. MicroDrop fails to start after upgrading `dmf_control_board` plugin
--------------------------------------------------------------------------

We're still trying to track down the root cause of this issue, but as a
workaround, try the following:

1.  Find the directory where MicroDrop is installed. We'll refer to this
    directory as `<microdrop_dir>` in the remaining steps.

    -   If MicroDrop was installed using the installer, it should be in
        `C:\Program Files (x86)\MicroDrop`.
    -   If using the portable version of MicroDrop, it will be wherever
        the archive was extracted (e.g.,
        `C:\Users\<username>\Desktop\microdrop-1.0`).

1.  Find the MicroDrop `plugins` directory. We'll refer to this
    directory as `<plugins_dir>` in the remaining steps.

    -   If MicroDrop was installed using the installer, it should be in
        `C:\Users\<username>\Documents\MicroDrop\plugins`.
    -   If using the portable version of MicroDrop, it should be in
        `<microdrop_dir>\MicroDrop\plugins`.

1.  Launch a Windows command prompt as adminstrator. The process may
    vary based on the version of Windows, but should be similar to the
    following:

    -   Press `Windows` key.
    -   Type `cmd`.
    -   Right-click on `Command Prompt` and select `Run
        as administrator`.
1.  Change directory into `<plugins_dir>\dmf_control_board` plugin
    directory:

        cd <plugins_dir>\dmf_control_board

1.  Run the following command to update/install the requirements for the
    updated control board plugin:

        <microdrop_dir>\python-2.7.9\python.exe -m pip install -r requirements.txt

1.  Start MicroDrop.
