<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- END doctoc generated TOC please keep comment here to allow auto update -->

- [Improvements to build/package/testing infrastructure](#improvements-to-buildpackagetesting-infrastructure)
- [Transition user interface to the browser](#transition-user-interface-to-the-browser)
- [New plugin framework](#new-plugin-framework)
- [MicroDrop protocols 2.0](#microdrop-protocols-20)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
**Table of Contents**

- [Improvements to build/package/testing infrastructure](#improvements-to-buildpackagetesting-infrastructure)
- [Transition user interface to the browser](#transition-user-interface-to-the-browser)
- [New plugin framework](#new-plugin-framework)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Improvements to build/package/testing infrastructure

For MicroDrop v2.0, we moved to a [Miniconda](http://conda.pydata.org/miniconda.html)-based installer. There's a lot of work to do in creating conda packages for all of our projects, making these packages cross-platform, and setting up automated build and testing triggered by git hooks.

## Transition user interface to the browser

We'd like to rewrite MicroDrop's user interface using a [Jupyter Lab](http://jupyterlab.github.io/jupyterlab/)/[PhosphorJS][phosphor.js] browser-based layout (e.g., existing [webui-plugin](https://github.com/wheeler-microfluidics/webui-plugin)). This will make it easier to install/maintain a version of MicroDrop that can easily run on different platforms including phones and tablets.

The plan is to have each component of the UI be packaged independently as a [PhosphorJS][phosphor.js] widget.  Each [PhosphorJS][phosphor.js] widget is a simple class that corresponds to a `<div>` tag in the browser window, which can be filled with arbitrary HTML (e.g., existing [webui-plugin](https://github.com/wheeler-microfluidics/webui-plugin)).

## New plugin framework

We are planning to transition to a new plugin framework using a [hub and spoke][hub-spoke] architecture (our current implementation is based on [zeromq](http://zeromq.org/) messaging). The goal is allow each plugin to operate as an independent process that registers with a [central hub](https://github.com/wheeler-microfluidics/zmq-plugin). Other goals of this framework are:

1. To be language agnostic (i.e., support plugins written in any language)
2. Allow plugins to run on a single computer or multiple computers connected over the network
3. Others?

Plugins can publish and subscribe to messages exposed through the hub. Some of this functionality is already implemented in MicroDrop 2.0 (e.g., the [central hub](https://github.com/wheeler-microfluidics/zmq-plugin), [dmf_device_ui_plugin](https://github.com/wheeler-microfluidics/dmf_device_ui_plugin)) but the intention is to migrate all existing plugins to using this framework and drop the PyUtilib-based system.

Some outstanding issues related to this process:
* [New hook for launching v2.0 plugins](https://github.com/wheeler-microfluidics/microdrop/issues/197)
* [Add support to specify plugin requirements as Conda packages (i.e., `conda-requirements.txt`)](https://github.com/wheeler-microfluidics/microdrop/issues/199)

## MicroDrop protocols 2.0

Current MicroDrop protocols consist of a list of steps that are executed sequentially. This makes it difficult to do things like conditional branching (e.g., based on input from a sensor). We'd like to develop a new protocol data structure that can support these types control flows and also a user interface for creating/editing them.

Related to the new protocol structure, we will need to create one or more new UI(s) for programming protocols.

For example:

 - Graphical flow chart/directed graph
 - Domain specific language?

[hub-spoke]: http://www.enterpriseintegrationpatterns.com/ramblings/03_hubandspoke.html
[phosphor.js]: http://phosphorjs.github.io/