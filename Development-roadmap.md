# MicroDrop v1.0: pyutilib Python plugins #

[[images/microdrop-local.png]]

See [here][v1.0-arch] for more details.

 - All code written in Python (version 2.7)
 - Single process executing GTK 2.0 main run loop
 - Functionality added to main run loop through **plugins**
 - Each **plugin**:
     * is implemented as a **Python class**
     * **optionally** implements one or more **callback methods** corresponding
       to **signals** that may be emitted by any plugin
     * **optionally** specifies a set of **application fields** to persist
       across application launches (e.g., application window [width and
       height][App])
     * **optionally** specifies a set of **step fields** to save for each
       step in a [protocol](Protocol) (e.g., actuation [voltage][Dmf1] and
       [frequency][Dmf2])
 - **Note: All plugin callbacks are executed within the main run loop process**

# MicroDrop v2.0: pyutilib Python plugins + ZeroMQ plugins #

[[images/plugins-hub-spoke.png]]

See [here][v2.0-arch] for more details. This is the current release branch and represents a transitional state between the existing MicroDrop [v1.0][v1.0-arch] and [v2.0][v2.0-arch] software architectures and lay the groundwork for the v3.0 release. The goals for this milestone include:

 - Converting all plugins to a new [Language agnostic][#203], **network compatible** [ZeroMQ plugin framework](ZeroMQ-plugin-framework): [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3APlugin%20framework)
 - Packaging all MicroDrop dependencies as [Conda][conda] packages: [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3APackaging)
   - This will improve reliability [#201], and allow rollback after installing/updating MicroDrop or plugins [#200]
 - Adding Linux support: [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3ALinux%20support)
 - Transitioning the user interface to the browser: [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3AWeb%20UI)
   - This will make it easier for users to install/update MicroDrop and should reduce support requirements

# MicroDrop v3.0: ZeroMQ plugins (including cloud/web UI plugin) #

[[images/microdrop-remote.png]]

Both [MicroDrop v1.0][v1.0-arch] and [MicroDrop v2.0][v2.0-arch] assume the MicroDrop application is running one-to-one to a computer connected to an instrument; however, embedded systems such as the [Raspberry Pi][rasp-pi] and [C.H.I.P.][chip] challenge this paradigm by making it possible to integrate the following capabilities directly into an embedded instrument (e.g., DropBot):

 - High-level control software
 - Network connectivity (e.g., Wi-Fi)

This introduces new software architecture possibilities, including **cloud-based control** of one or more **network-enabled instruments**.

Below, we list some milestones towards a **cloud-based** MicroDrop architecture:

**Legend** - **[x]**: Done, **[i]**: In progress, **[ ]**: To do

 - **[i]** Develop web-browser based MicroDrop UI (see [webui-plugin][webui-plugin] and [#202])
 - **[ ]** Bundle MicroDrop and dependencies (after removing GTK code from core application) as [Conda][conda] packages that can run on embedded ARM processors (e.g., [Raspberry Pi][rasp-pi] and [C.H.I.P.][chip]) [#213]
 - **[ ]** Remote monitoring/control: [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3ARemote%20monitoring%2Fcontrol)
     * **[ ]** Bridge from WebRTC data channel to MicroDrop v2.0 [`zmq-plugin` API][zmq-plugin].
     * **[ ]** Connect to remote WebRTC video stream from [MicroDrop web browser UI][webui-plugin].
     * **[ ]** Send commands to remote DropBot WebRTC from [MicroDrop web browser UI][webui-plugin] through WebRTC data channels.
 - **[ ]** Develop new protocol format: [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3AProtocols)

[#200]: https://github.com/wheeler-microfluidics/microdrop/issues/200
[#201]: https://github.com/wheeler-microfluidics/microdrop/issues/201
[#202]: https://github.com/wheeler-microfluidics/microdrop/issues/202
[#203]: https://github.com/wheeler-microfluidics/microdrop/issues/203
[#204]: https://github.com/wheeler-microfluidics/microdrop/issues/204
[#205]: https://github.com/wheeler-microfluidics/microdrop/issues/205
[#213]: https://github.com/wheeler-microfluidics/microdrop/issues/213
[App]: https://github.com/wheeler-microfluidics/microdrop/blob/4542b056397735ce1e7fbaec5f126c5a53e544a2/microdrop/app.py#L112-L113
[Dmf1]: https://github.com/wheeler-microfluidics/dmf_control_board_plugin/blob/release-v1.0/__init__.py#L251-L253
[Dmf2]: https://github.com/wheeler-microfluidics/dmf_control_board_plugin/blob/release-v1.0/__init__.py#L256-L258
[zmq]: http://zeromq.org/
[zmq-plugin]: https://github.com/wheeler-microfluidics/zmq-plugin
[zmq-hub]: http://zmq-plugin.readthedocs.io/en/latest/zmq_plugin.html#zmq_plugin.hub.Hub
[md-zmq-hub]: https://github.com/wheeler-microfluidics/microdrop/blob/19d4393a26a556ed79b902c12d98c50d23578c5c/microdrop/core_plugins/zmq_hub_plugin/__init__.py#L76-L97
[pca]: https://software.sandia.gov/trac/pyutilib/export/1831/pyutilib.component.doc/trunk/doc/plugin/pca.pdf
[ioloop]: http://pyzmq.readthedocs.io/en/latest/eventloop.html
[chip]: https://getchip.com/pages/chip
[rasp-pi]: https://www.raspberrypi.org/
[webui-plugin]: https://github.com/wheeler-microfluidics/webui-plugin
[conda]: http://conda.pydata.org/docs/
[v1.0-arch]: https://github.com/wheeler-microfluidics/microdrop/wiki/MicroDrop-v1.0-software-architecture
[v2.0-arch]: https://github.com/wheeler-microfluidics/microdrop/wiki/MicroDrop-v2.0-software-architecture