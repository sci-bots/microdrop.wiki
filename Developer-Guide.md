## Getting Started

MicroDrop is developed primarily in the [[Python|http://python.org/]] programming language. It has been designed with a [plugin framework](#plugin-framework) that makes it easy for developers to add custom functionality. Plugins are a great way to do things like add an interface to a new kind of hardware, sensor, etc. If you'd like to do something that cannot be accomplished through a plugin, you may want to try doing some core development by downloading the source code and setting up the development environment. In either case, we suggest that you read our [Coding Style](http://microfluidics.utoronto.ca/trac/dropbot/wiki/CodingStyle) document.

If you're new to programming in Python, we've compiled a list of [Programming Resources](http://microfluidics.utoronto.ca/trac/dropbot/wiki/ProgrammingResources) that should help get you up to speed quickly.

## Setting up the MicroDrop development environment

You can develop MicroDrop using the official installer version (as described in the [[Quick Start Guide]]) or you can install MicroDrop within an [[existing Python distribution|Advanced Installation Options]]. In either case, once you have a working version, simply clone the [[MicroDrop github repository|https://github.com/wheeler-microfluidics/microdrop]] and install the development version using pip and the -e (editable) switch:

```
pip install -e <path to local microdrop git repository>
```

## Building the Windows installer

**TODO** Update for Conda-based installer

# Issue tracker and mailing list

We use github for [issue tracking](https://github.com/wheeler-microfluidics/microdrop/issues) and have a [DropBot ​development mailing list](https://groups.google.com/forum/#!forum/dropbot-dev) for reporting issues or asking questions related to DropBot and/or MicroDrop.

## Plugin framework

MicroDrop's plugin framework uses the [Plugin Component Architecture](https://software.sandia.gov/trac/pyutilib/export/1831/pyutilib.component.doc/trunk/doc/plugin/pca.pdf) from the [PyUtilib project](https://software.sandia.gov/trac/pyutilib), which is based on the framework used in the [Trac project](http://trac.edgewall.org/wiki/TracDev/ComponentArchitecture).

Here's a [link to PowerPoint slides](https://github.com/wheeler-microfluidics/microdrop/files/2012-05-25-Microdrop plugin tutorial.pptx) from a tutorial on developing MicroDrop plugins.