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

For new users, we recommend installing the [latest MicroDrop 2.0 - Windows `.exe`](https://github.com/wheeler-microfluidics/microdrop/releases/latest) according to the [[User Guide|User Guide]].

For previous users upgrading from v1.0 to v2.0, there are a few caveats to consider:

1. Protocols created with MicroDrop v1.0 are not compatible with v2.0.
2. MicroDrop v1.0 plugins are not compatible with v2.0.
3. DMF device files have a new format (v1.0 devices can be imported into v2.0).

Development of MicroDrop v1.0 is no longer active, so we recommend that everyone upgrade to the v2.0 release; however, we recognize that some users may wish to continue using existing protocols, plugins, etc. For these users, the following instructions describe our recommended method for installing bother versions (Microdrop v1.0 and v2.0) side-by-side.

## Installing MicroDrop v1.0 as a separate environment ##

 1. **Back up** existing MicroDrop **profile** directory (e.g.,
    `<Documents>\MicroDrop`) containing `devices` and `plugins` subdirectories.
 2. **Uninstall** existing MicroDrop installation (if applicable).
     - For portable installations, move the **profile** directory out of the 
       portable release (e.g., to `<Documents>\MicroDrop`) and delete portable
       installation directory.
 3. Install the [latest MicroDrop 2.0 - Windows `.exe`](https://github.com/wheeler-microfluidics/microdrop/releases/latest) according to the [[User Guide|User Guide]].
 4. Once v2.0 has been installed, launch the Microdrop environment prompt and run the following command:
```
conda create -n v1.0 -c wheeler-microfluidics "microdrop>=1.0,<2.0" microdrop-launcher
```