<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents** *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Plugin structure](#plugin-structure)
  - [\_\_init\_\_.py](#%5C_%5C_init%5C_%5C_py)
  - [properties.yml](#propertiesyml)
  - [hooks](#hooks)
    - [on_plugin_install](#on_plugin_install)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

**See [project page][project-page]**

## Introduction

MicroDrop v1.0's plugin framework was based on the [Plugin Component Architecture](https://software.sandia.gov/trac/pyutilib/export/1831/pyutilib.component.doc/trunk/doc/plugin/pca.pdf) from the [PyUtilib project][pyutilib], which itself was based on the framework used in the [Trac project](http://trac.edgewall.org/wiki/TracDev/ComponentArchitecture).

Going forward, we aim to replace this framework with a new one based on [zeromq](http://zeromq.org/) sockets, with the goals of:

 1. supporting plugins written in any language
 2. allowing plugins to run in separate processes on the same or different computers connected over the network
 3. running the main process (i.e., the event loop) to run on one computer (perhaps an embedded system integrated into the DropBot on a raspberry PI or similar) which can then be controlled by one or more remote/thin clients (e.g., on other PCs, phones, or tablets)

## Plugin structure

A MicroDrop plugin is simply a file folder (which can be installed from an archived `*.zip` or `*.tar.gz` file) containing the following files (at a minimum):

```
/
  __init__.py
  properties.yml
  hooks /
          Windows /
                    on_plugin_install.bat
          Linux /
                    on_plugin_install.sh
```

### \_\_init\_\_.py

This file is necessary for [PyUtilib][pyutilib] based plugins, in which plugins are loaded by importing the plugin root directory. This should probably be replaced by an `on_plugin_start` hook (or similar) which will start a separate plugin process in a way that is language agnostic. See [this issue][197].

### properties.yml

A [YAML](https://en.wikipedia.org/wiki/YAML) file which contains plugin metadata. For example, here are the contents of the `properties.yml` file from the [dmf_control_board_plugin](https://github.com/wheeler-microfluidics/dmf_control_board_plugin):

```
{
  package_name: dmf_control_board_plugin,
  plugin_name: wheelerlab.dmf_control_board_plugin,
  version: 2.2.4
}
```

Here's a description for each of the metadata keys:

* `package_name`: name of the folder in which the plugin will be extracted (must be a valid Python package name and unique across all plugins). **Note: maybe we don't need this if we're not importing plugins as Python packages?**
* `plugin_name`: MicroDrop plugin name (must be unique across all plugins)
* `version`: plugin version

### hooks

The following plugin hooks are defined. For Windows, these are `*.bat` files stored in the `hooks/Windows` folder. For Linux/Mac OS, they are `*.sh` files stored in the `hooks/Linux` folder.  (See also [this issue][197])

#### on_plugin_install

Called immediately after a plugin has been extracted but before it is launched. This file is commonly used to install plugin requirements (e.g., using pip). This script receives the path to the Python executable as it's first argument.

**Note: how can we generalize this? Plugins written in other languages will probably require similar information (i.e., if we had a node.js plugin, it would need the path to node.exe). See [this issue][198] for more info.**

## Packaging plugins

We currently use a `release.py` file included in each plugin's code repository to generate the `properties.yml` metadata file and package the plugin in a `*.tar.gz` archive file. The plugin `version` field is generated from each plugin's git repository (currently using the [`microdrop_utility.Version.from_git_repository`](https://github.com/wheeler-microfluidics/microdrop_utility/blob/d5863610d268d3cf35d8562e9d04730a32f76980/microdrop_utility/__init__.py#L185) method).

Here are some ideas to support current use and language agnostic plugins down the road (note that not all of these need to be done all at once, or at all):

1. Formally define our plugin version scheme (this might also be an opportunity to adopt the same versioning as the Conda build tool uses?). See [this issue][198]
2. Write a command line tool to return the version string given a path to a git repository root and package this command line tool as a Conda package. See [this issue][198]
3. Create a tool similar to Conda build (maybe we can figure out a way to actually use Conda build?) to package up a plugin release (replacing `release.py`). Even if we used Conda build to package plugins, we could still manually host and install those plugins like we are doing now.

[project-page]: https://github.com/wheeler-microfluidics/microdrop/projects/1
[pyutilib]: https://software.sandia.gov/trac/pyutilib]
[197]: https://github.com/wheeler-microfluidics/microdrop/issues/197
[198]: https://github.com/wheeler-microfluidics/microdrop/issues/198
[199]: https://github.com/wheeler-microfluidics/microdrop/issues/199