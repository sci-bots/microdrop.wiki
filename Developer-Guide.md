\[\[PageOutline\]\] {{{ \#!md

Update
======

We're migrating to new installer method based on [PortablePython](http://portablepython.com), so some of this information is likely to change in the near future. See [here](PortablePythonBuild) for more details.

}}}

= Getting Started = ''MicroDrop'' is developed primarily in the \[http://python.org/ Python\] programming language. It has been designed with a \[\#Pluginframework plugin framework\] that makes it easy for developers to add custom functionality. Plugins are a great way to do things like add an interface to a new kind of hardware, sensor, etc. If you'd like to do something that cannot be accomplished through a plugin, you may want to try doing some core development by downloading the source code and setting up the development environment. In either case, we suggest that you read our \[http://microfluidics.utoronto.ca/trac/dropbot/wiki/CodingStyle CodingStyle\] document.

If you're new to programming in Python, we've compiled a list of \[http://microfluidics.utoronto.ca/trac/dropbot/wiki/ProgrammingResources ProgrammingResources\] that should help get you up to speed quickly.

= Seting up the MicroDrop development environment = There are several programs that you'll need to install before you can start developing. Instructions for installing these dependencies are available for \[SetupDevEnvironmentWindows Windows 7\] and for \[SetupDevEnvironmentLinux Ubuntu\].

= Building Windows executable and installer = Assuming that you've got your development environment setup properly, creating an executable and Windows installer should be as simple as going to the root "microdrop" folder and typing the command {{{scons}}}. This command will cause a few things to happen: 1. It will generate documentation in the "microdrop/doc" directory. 1. It will create an executable distribution in the "microdrop/dist/microdrop" folder. This folder is a self-contained version of the ''MicroDrop'' program and can be copied and run on another Windows computer. 1. Finally, the {{{scons}}} command will generate a Windows installer file "microdrop/microdrop-a.b.c.msi", where a.b.c is the software version. You can use this file to install ''MicroDrop'' on another computer. If the computer already has an older version installed, it will be updated.

= Mailing list = Sign up for the developer \[https://groups.google.com/group/microdrop-dev mailing list\].

= Plugin framework = ''MicroDrop's'' plugin framework uses the \[https://software.sandia.gov/trac/pyutilib/export/1831/pyutilib.component.doc/trunk/doc/plugin/pca.pdf Plugin Component Architecture\] from the \[https://software.sandia.gov/trac/pyutilib PyUtilib project\], which is based on the framework used in the \[http://trac.edgewall.org/wiki/TracDev/ComponentArchitecture Trac project\].
