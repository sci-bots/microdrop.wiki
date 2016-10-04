# **TL;DR** #

## **Install** the latest **MicroDrop v1.0 release** ##

 1. **Back up** existing MicroDrop **profile** directory (e.g., `<Documents>\Microdrop`) containing `devices` and `plugins` subdirectories.
 2. **Uninstall** existing MicroDrop installation (if applicable).
     - For portable installations, move **profile** directory out of portable release (e.g., to `<Documents>\Microdrop`) and delete portable installation directory.
 3. **Download** latest [Microdrop 1.0 - Windows x86 `.exe`][1].
 4. **Run** installer.  When prompted during installation, we recommend installing for current user only (does not require admin privileges).

## **Launch** ##

After installing, MicroDrop can be **launched** using the **"MicroDrop"** shortcut (see shortcuts below).

![MicroDrop shortcuts](images/microdrop-shortcuts.png)

## **Import** profile ##

If existing **profile** directory is not automatically found, it can be manually **imported** by launching the **"MicroDrop Profile Manager"** shortcut.

--------------------------------------------------

# Background #

Recently, we've been encountering issues with installed and portable versions of MicroDrop (e.g., [`dll` errors][2]).  These issues seem to be related to the Python distribution we included in previous releases.

We have now switched to using a Conda-based Python distribution, which is actively supported and contains recent builds of important packages, including `pandas`, `numpy`, etc.  If you are already using a Conda Python distribution, see `Installing MicroDrop package in Conda` to install **MicroDrop** within your existing .

# Previous MicroDrop installations #

The MicroDrop application is written in Python and relies on numerous dependencies, including a Python distribution, `GTK`, `GStreamer`, `numpy`, `scipy`, and many others.  Unfortunately, there hasn't been a standardized mechanism to easily all of these dependencies.

Prior to the current release, we bundled the MicroDrop application along with all dependencies for Windows under two different forms:

 1. An installer (which we'll refer to as the *"old installer"*).
 2. A self-extracting portable application.
 
## Old installer ##

In the case of the *old installer*, upon first launch, MicroDrop would create a **profile** directory under `<Documents>\Microdrop` containing subdirectories for *devices, plugins, etc.*

## Portable application ##

Once extracted, the *portable application* would contain a **profile** directory named `Microdrop` containing subdirectories for *devices, plugins, etc.*

# Issues with existing releases #

To 
Most recently, we 

uninstall any existing MicroDrop installations

Previously, 


Recently, we've encountered


[1]: https://github.com/wheeler-microfluidics/microdrop/releases/download/v1.0.post69/MicroDrop-1.0.post69-Windows-x86.exe