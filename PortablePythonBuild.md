<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [**WARNING** PortablePython support has been deprecated in favour of Miniconda](#warning-portablepython-support-has-been-deprecated-in-favour-of-miniconda)
- [Overview](#overview)
- [PortablePython: MicroDrop edition](#portablepython-microdrop-edition)
  - [Creating a custom PortablePython build with MicroDrop binary dependencies](#creating-a-custom-portablepython-build-with-microdrop-binary-dependencies)
    - [Supported packages](#supported-packages)
    - [Unsupported packages](#unsupported-packages)
    - [Including custom dependencies in PortablePython build](#including-custom-dependencies-in-portablepython-build)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# **WARNING** PortablePython support has been deprecated in favour of [Miniconda](http://conda.pydata.org/miniconda.html)


***

# Overview #

This page discusses the development of a MicroDrop distribution based on [fork][1] of the [PortablePython][2] project.

# PortablePython: MicroDrop edition #

## Creating a custom PortablePython build with MicroDrop binary dependencies ##

The goal is to collect all MicroDrop Python package dependencies that cannot be installed in Windows using `pip` without a modified environment.  This includes packages that currently must be installed using `.msi` or `.exe` installers.

### Supported packages ###

Luckily, most of these packages are supported by PortablePython out-of-the-box, including:

  - `numpy`
  - `scipy`
  - `pywin32`
  - `matplotlib`
  - `lxml`
  - `pygtk`

Some other packages that might be of interest include:

  - `pandas`
  - `PIL`: Python Imaging Library
  - `pyscripter`: Python IDE

### Unsupported packages ###

While most binary Python packages are already supported by PortablePython the following MicroDrop dependencies are not:

  - `pymunk`: Used to perform collision detection to determine the electrode associated with a `click` action in the device area of the GUI.
  - [`PyVISA`][3]: *"The PyVISA package enables you to control all kinds of measurement equipment through various busses (GPIB, RS232, USB) with Python programs."*
  - `pyzmq`: Python bindings for ZeroMQ.
  - `sympy`: Python library for symbolic mathematics.

### Including custom dependencies in PortablePython build ###

While the packages listed in the previous section are not included in PortablePython by default, we should be able to [modify the PortablePython build scripts][4] to download and include the libraries in a similar fashion to how the default packages are handled.  This would include using the [Universal Extractor][5] tool to extract the contents of the Python `.exe` files to copy the necessary files to the site-packages directory of the PortablePython distribution.


[1]: https://github.com/cfobel/portablepython/tree/microdrop
[2]: http://portablepython.com
[3]: http://pyvisa.readthedocs.org/en/latest/
[4]: /microdrop/ticket/144
[5]: http://legroom.net/software/uniextract
