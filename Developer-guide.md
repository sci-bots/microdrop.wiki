<!-- vim-markdown-toc GFM -->

* [Getting started](#getting-started)
* [Setting up the MicroDrop development environment](#setting-up-the-microdrop-development-environment)
* [MicroDrop executable releases](#microdrop-executable-releases)
    * [`sci-bots/microdrop`](#sci-botsmicrodrop)
    * [`sci-bots/microdrop-exe`](#sci-botsmicrodrop-exe)
    * [`sci-bots/microdrop-squirrel`](#sci-botsmicrodrop-squirrel)
* [Issue tracker and mailing list](#issue-tracker-and-mailing-list)
* [Plugin framework](#plugin-framework)

<!-- vim-markdown-toc -->

# Getting started

MicroDrop is developed primarily in the [[Python|http://python.org/]] programming language. It has been designed with a [plugin framework](#plugin-framework) that makes it easy for developers to add custom functionality. Plugins are a great way to do things like add an interface to a new kind of hardware, sensor, etc. If you'd like to do something that cannot be accomplished through a plugin, you may want to try doing some core development by downloading the source code and setting up the development environment. In either case, we suggest that you read our [Coding Style](http://microfluidics.utoronto.ca/trac/dropbot/wiki/CodingStyle) document.

If you're new to programming in Python, we've compiled a list of [Programming Resources](http://microfluidics.utoronto.ca/trac/dropbot/wiki/ProgrammingResources) that should help get you up to speed quickly.

------------------------------------------------------------------------

# Setting up the MicroDrop development environment

MicroDrop is bundled as a Conda package, with all dependencies managed as Conda dependencies.  The easiest way to set up a development environment is to:

 1. **Install [Miniconda for Windows 32-Bit Python 2.7](https://repo.anaconda.com/miniconda/Miniconda2-latest-Windows-x86.exe)** from [here](https://conda.io/en/latest/miniconda.html).
    - _NOTE: We recommend DISABLING the default setting in the Miniconda installer, such that the Miniconda Python IS NOT set as your default system Python._
 2. **Launch a Command Prompt session**.
 3. **Change directory into the installed Miniconda directory** (e.g., `C:\Users\<username>\Miniconda2`).
 4. **Update the `conda` package to version 4.6 or later** and **configure Powershell** to automatically activate the Conda environment upon launching a prompt:
    ```sh
    Scripts\conda.exe update conda
    Scripts\conda.exe init powershell
    ```
 3. **Download the [`environment.yaml` file][md-exe-env]** from the [`microdrop-exe` project][md-exe].
 4. **Launch a Powershell prompt.**
 5. Follow all but the final step from the [**Build** section][md-exe-build] of the [`microdrop-exe` **README**][md-exe], i.e.:
    ```sh
    conda env create -n microdrop-dev --file environment.yaml
    conda activate microdrop-dev
    # Link all available plugins to enabled directory
    python -m mpm.bin.api enable $(dir $env:CONDA_PREFIX\share\microdrop\plugins\available)
    ```
 6. **Install `conda-dev`**: `conda install -c sci-bots conda-dev`.
 7. **Clone the [MicroDrop github repository](https://github.com/sci-bots/microdrop)** and **link the working `microdrop` directory into the Conda environment**:
    ```sh
    git clone https://github.com/sci-bots/microdrop
    cd microdrop
    link-py-dev microdrop
    ```

[md-exe-env]: https://github.com/sci-bots/microdrop-exe/raw/master/environment.yaml
[md-exe]: https://github.com/sci-bots/microdrop-exe#build
[md-exe-build]: https://github.com/sci-bots/microdrop-exe#build

------------------------------------------------------------------------

# MicroDrop executable releases

We use a three stage toolchain to go from a MicroDrop development environment to an auto-updating installer/application:

[![](http://www.plantuml.com/plantuml/png/bOx1QiCm44Jl_WhzWADx32NGNWk17aCEQtcnHQLTLRigwTzNgWaO6afzMsPsPjv95BAM6BhZvRAe9ZbQEtjTodXm7Aqutu-iOgDtcQVCoVoMhbTp_jA5oJupJM0Ik7UOSUZw9_FQdbvQRlMGFdrcYaWw_7kpnnkQntBTLkRmixMZpMOC289YpfmLne0RqkgxiehhMrtP0IiVnUSQD7zuZx7lWTQy2TrPxHjgIGUyRM6XAFSbJQ2UPWCf1U_gpMGzYK88c1kzAAUXEo5D9OPl)](http://www.plantuml.com/plantuml/uml/bOx1QiCm44Jl_WhzWADx32NGNWk17aCEQtcnHQLTLRigwTzNgWaO6afzMsPsPjv95BAM6BhZvRAe9ZbQEtjTodXm7Aqutu-iOgDtcQVCoVoMhbTp_jA5oJupJM0Ik7UOSUZw9_FQdbvQRlMGFdrcYaWw_7kpnnkQntBTLkRmixMZpMOC289YpfmLne0RqkgxiehhMrtP0IiVnUSQD7zuZx7lWTQy2TrPxHjgIGUyRM6XAFSbJQ2UPWCf1U_gpMGzYK88c1kzAAUXEo5D9OPl)

Each of the following three sections describes one of the stages in the MicroDrop application release toolchain.

## `sci-bots/microdrop`

See [**Setting up the MicroDrop development environment**](#setting-up-the-microdrop-development-environment) above for instructions on setting up MicroDrop Conda development environment.

While MicroDrop can be launched directly within the development environment, the Conda environment includes many files not explicitly required for MicroDrop, which results in an environment that is quite large and can take over 10 minutes to install/uninstall.  To reduce the size and prune unnecessary files, we generate portable executable releases using [`py2exe`][py2exe] (see the [`sci-bots/microdrop-exe`](#sci-botsmicrodrop-exe) section below).

## `sci-bots/microdrop-exe`

MicroDrop Windows executable releases are built using `py2exe`.  The configuration for building these releases is available in the [`microdrop-exe` project][md-exe].  Pre-built portable releases are available as self-extracting [`microdrop-exe` GitHub releases][mde-releases].

Any [`microdrop-exe` GitHub release][mde-releases] may be extracted and run in-place by executing the contained `MicroDrop.exe`.  However, to improve user experience, we also build a simple, one-click installer that installs updates automatically (see the [`sci-bots/microdrop-squirrel` section](#sci-botsmicrodrop-squirrel) below).

## `sci-bots/microdrop-squirrel`

We utilize the [Squirrel][squirrel] installation and update framework to wrap [`microdrop-exe` GitHub releases][mde-releases] as a self-updating Windows desktop application. The [`sci-bots/microdrop-squirrel` project][md-squirrel] includes:

 - a simple launcher app that provides an interface between the [Squirrel][squirrel] updating mechanism and the MicroDrop executable release; and
 - a `build.py` script which, given the URL of a [`microdrop-exe` GitHub release][mde-releases], creates a corresponding Squirrel release.

See the [`sci-bots/microdrop-squirrel` **README**][md-squirrel] for more information.

**Note: the latest version of the installer/application is available at:** https://sci-bots.com/microdrop-releases/Setup.exe

[mde-releases]: https://github.com/sci-bots/microdrop-exe/releases
[squirrel]: https://github.com/Squirrel/Squirrel.Windows/
[md-squirrel]: https://github.com/sci-bots/microdrop-squirrel
[py2exe]: http://www.py2exe.org/

------------------------------------------------------------------------

# Issue tracker and mailing list

For viewing open tickets and reporting new issues, use the github [issue tracker](https://github.com/wheeler-microfluidics/microdrop/issues). You can also join the [DropBot ​development mailing list](https://groups.google.com/forum/#!forum/dropbot-dev) to report issues or ask questions related to DropBot and/or MicroDrop.

------------------------------------------------------------------------

# Plugin framework

MicroDrop's plugin framework uses the [Plugin Component Architecture](https://software.sandia.gov/trac/pyutilib/export/1831/pyutilib.component.doc/trunk/doc/plugin/pca.pdf) from the [PyUtilib project](https://software.sandia.gov/trac/pyutilib), which is based on the framework used in the [Trac project](http://trac.edgewall.org/wiki/TracDev/ComponentArchitecture).

Here's a [link to PowerPoint slides](https://github.com/sci-bots/microdrop/wiki/files/2012-05-25-Microdrop%20plugin%20tutorial.pptx) from a tutorial on developing MicroDrop plugins.
