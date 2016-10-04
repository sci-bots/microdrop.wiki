<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [**Install** the latest **MicroDrop v1.0 release**](#install-the-latest-microdrop-v10-release)
  - [**Shortcuts**](#shortcuts)
  - [**Import** profile](#import-profile)
- [Profile Manager **(new)**](#profile-manager-new)
  - [Import profile](#import-profile)
  - [Remove profile](#remove-profile)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# **Install** the latest **MicroDrop v1.0 release** #

 1. **Back up** existing MicroDrop **profile** directory (e.g.,
    `<Documents>\Microdrop`) containing `devices` and `plugins` subdirectories.
 2. **Uninstall** existing MicroDrop installation (if applicable).
     - For portable installations, move **profile** directory out of portable
       release (e.g., to `<Documents>\Microdrop`) and delete portable
       installation directory.
 3. **Download** latest [Microdrop 1.0 - Windows x86 `.exe`][1].
 4. **Run** installer.  When prompted during installation, we recommend
    installing for current user only (does not require admin privileges).

<img align="right" src="https://github.com/wheeler-microfluidics/microdrop/wiki/images/microdrop-shortcuts.png" />

## **Shortcuts** ##

 - **Documentation**: Open [online MicroDrop documentation][readthedocs].
 - **GitHub project**: Open MicroDrop [GitHub project page][github].
 - **MicroDrop Profile Manager**: Launch MicroDrop profile manager.
 - **MicroDrop environment prompt**: Launch Windows command prompt with
   MicroDrop Conda environment activated.
 - **MicroDrop**: Launch MicroDrop if only one **profile** is available
   *(default)*.  Otherwise, launch **MicroDrop Profile Manager** to select
   **profile** to launch.
     * **Tip**: Right-click on shortcut to **pin** to **taskbar** for easy
       access.

## **Import** profile ##

If existing **profile** directory is not automatically found, it can be
manually **imported** by launching the **"MicroDrop Profile Manager"**
shortcut.

See **Profile manager** section below.

# Profile Manager **(new)** #

In environments where, for example, multiple users are using the same computer
to perform MicroDrop experiments, it can be helpful to create separate
MicroDrop **profiles**.  Each MicroDrop **profile** contains **devices** and
**plugins**, as well as **experiment logs**.

The **MicroDrop Profile Manager** provides an interface to manage one or more
MicroDrop profiles.  Initially, the **default profile path** (i.e.,
`<Documents>\Microdrop`) is listed.

As shown below:

 - Profiles are **listed** according when they were last launched, with the
   **most recently used profile first**.
 - Existing profiles may be **imported**.
 - Listed profiles may be **removed** from the profile list (and optionally
   **deleted** entirely).
 - Listed profiles may be **opened** in the system file browser.
 - MicroDrop may be **launched** using any of the listed profiles.

![MicroDrop Profile Manager](https://github.com/wheeler-microfluidics/microdrop/wiki/images/microdrop-plugin-manager-annotated.png)

## Import profile ##

When an existing **profile** is imported, **plugin** dependencies are installed
while the following dialog is displayed:

![MicroDrop Profile Manager - install dependencies](https://github.com/wheeler-microfluidics/microdrop/wiki/images/plugin-manager-install-dependencies.png)

## Remove profile ##

The following **dialog** is displayed when the **Remove** button for a listed
profile is **clicked**:

![MicroDrop Profile Manager - remove profile](https://github.com/wheeler-microfluidics/microdrop/wiki/images/plugin-manager-remove.png)

Clicking the **Remove** button in the dialog removes the corresponding
**profile** from the list, but **does not** delete any files.  The **profile**
can be imported to add it back to the profile list.

**Warning:** Clicking the **Remove with data** button in the dialog removes the
corresponding **profile** from the list, **and deletes the profile directory**.
This **cannot be undone**.


[1]: https://github.com/wheeler-microfluidics/microdrop/releases/download/v1.0.post69/MicroDrop-1.0.post69-Windows-x86.exe
[github]: https://github.com/wheeler-microfluidics/microdrop/tree/release-1.0
[readthedocs]: http://microdrop.readthedocs.io/
