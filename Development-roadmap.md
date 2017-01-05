# MicroDrop v1.0: pyutilib Python plugins #

[[images/microdrop-local.png]]

See [here](MicroDrop-v1.0-software-architecture) for more details.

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

See [here](MicroDrop-v2.0-software-architecture) for more details.

 - convert all plugins to new [Language agnostic][#203], **network compatible** [ZeroMQ plugin framework](ZeroMQ-plugin-framework) | [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3APlugin%20Framework)
 - package all MicroDrop dependencies as [Conda][conda] packages | [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3APackaging)
  - [#201] Configure continuous integration to build/test [Conda][conda] packages
  - this will allow rollback after installing/updating MicroDrop or plugins [#200]
 - add Linux support | [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3ALinux%20support)
 - transition user interface to the browser | [open issues](https://github.com/wheeler-microfluidics/microdrop/labels/cat%3AWeb%20UI)

# MicroDrop v3.0: ZeroMQ plugins (including cloud/web UI plugin) #

[[images/microdrop-remote.png]]

Both [MicroDrop v1.0](MicroDrop-v1.0-software-architecture) and [MicroDrop v2.0](MicroDrop-v2.0-software-architecture) assume the MicroDrop application is running one-to-one to a computer connected to an instrument. However, embedded systems such as the [Raspberry Pi][rasp-pi] and [C.H.I.P.][chip] challenge this paradigm by making it possible to integrate the following capabilities directly into an embedded instrument (e.g., DropBot):

 - High-level control software
 - Network connectivity (e.g., Wi-Fi)

This introduces new software architecture possibilities, including **cloud-based control** of one or more **network-enabled instruments**.

Below, we list some milestones towards a **cloud-based** MicroDrop architecture:

**Legend** - **[x]**: Done, **[i]**: In progress, **[ ]**: To do

 - **[i]** Develop web-browser based MicroDrop UI (see [webui-plugin][webui-plugin] and [issue 202][#202])
 - **[ ]** Bundle MicroDrop and dependencies (after removing GTK code from core application) as [Conda][conda] packages
     * **[ ]** ARM (e.g., [Raspberry Pi][rasp-pi] and [C.H.I.P.][chip])
 - **[ ]** Remote monitoring
     * **[ ]** WebRTC video stream from webcam connected to embedded computer (e.g., [Raspberry Pi][rasp-pi] and [C.H.I.P.][chip])  (see [issue #205][#205])
     * **[ ]** Bridge from WebRTC data channel to MicroDrop v2.0 [`zmq-plugin`
       API][zmq-plugin].
     * **[ ]** Connect to remote WebRTC video stream from [MicroDrop web
       browser UI][webui-plugin].
     * **[ ]** Send commands to remote DropBot WebRTC from [MicroDrop web
       browser UI][webui-plugin] through WebRTC data channels.
 - **[ ]** Develop new protocol format (see [issue #204][#204])

[#200]: https://github.com/wheeler-microfluidics/microdrop/issues/200
[#201]: https://github.com/wheeler-microfluidics/microdrop/issues/201
[#202]: https://github.com/wheeler-microfluidics/microdrop/issues/202
[#203]: https://github.com/wheeler-microfluidics/microdrop/issues/203
[#204]: https://github.com/wheeler-microfluidics/microdrop/issues/204
[#205]: https://github.com/wheeler-microfluidics/microdrop/issues/205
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