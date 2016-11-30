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

If you can't find the solution to your problem here, check the [DropBot dev list](https://groups.google.com/forum/#!forum/dropbot-dev). Please search the archived messages first, but if that fails, send an email to the list and we'll be happy to help.

1. MicroDrop fails to start after upgrading
-------------------------------------------

The most common cause of this problem is an incompatible plugin. The
easiest fix is to delete everything in your plugins directory (usually
located at `Documents\MicroDrop\plugins`), then restart the
application and reinstall the latest version of each plugin.

2. MicroDrop fails to start after upgrading `dmf_control_board` plugin
--------------------------------------------------------------------------

If your version of MicroDrop is < v2.4, try updating to the latest version using the [[Quick start guide]]. If you're MicroDrop version is >= v2.4 and you are still experiencing this issue, please send an email to the [DropBot dev list](https://groups.google.com/forum/#!forum/dropbot-dev).