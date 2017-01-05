# Motivation #

As described [here](MicroDrop-v1.0-software-architecture), all MicroDrop v1.0
code:

 - is written in Python (version 2.7)
 - executes within a single process executing GTK 2.0 main run loop

Within MicroDrop v1.0, all code is organized in plugins based on the
**[PyUtilib Component Architecture][pca]** plugin framework from the [PyUtilib
project][pyutilib], which itself was based on the framework used in the [Trac
project][trac-ca].

Since all code is contained within plugins (either **core plugins** or **user
plugins**) the plugin framework is the heart of the **MicroDrop** application.

Since the **[PyUtilib Component Architecture][pca]** plugin framework was
[first introduced into MicroDrop][init-plugin] in 2011, it has encouraged us to
develop code that is **modular** and **extensible**.

However, a lot has changed since then:

  - MicroDrop is now used by [labs around the world][dropbots]
  - MicroDrop interfaces with various hardware (through plugins), including:
      * Digital microfluidics control systems ([DropBot][dropbot] and
        [OpenDrop][opendrop])
      * [Syringe pumps][syringe]
      * Auto-sampler (using [Analyst control plugin][analyst-plugin] to
        interface with [Analyst software][analyst] from SCIEX)
  - Users are interested in developing custom functionality.
  - Embedded systems such as the [Raspberry Pi][rasp-pi] and [C.H.I.P.][chip]
    present incredible potential for new system paradigms.
  - Javascript has matured into a popular server/application language (thanks
    in large part to [Node.js][nodejs])

With **MicroDrop v2.0**, our goal is to pivot development to take these
points (and more) into consideration.

At a high-level, the goals of MicroDrop v2.0 are to:

 1. Migrate to **plugin framework** that is:
       - **Language agnostic**
       - **Network compatible** (e.g., supports communication over TCP)
 2. **Remove all UI code from core MicroDrop application** by migrating all UI
    (i.e., GTK 2.0) code to non-core plugins.

Since the most significant changes in MicroDrop v2.0 involve changes to the
plugin framework, below we describe the properties of the plugin framework of
MicroDrop v1.0 followed by the proposed MicroDrop v2.0 plugin framework.


## MicroDrop v1.0 (PyUtilib) plugins ##

As described above, MicroDrop v1.0's plugin framework was based on the [Plugin
Component Architecture][pca] from the [PyUtilib project][pyutilib].

**Advantages**:

 - Leverage [existing framework][pca] for registering, enabling, and disabling
   plugins

**Disadvantages**:

 - Python-specific; requires plugins to be written in Python
 - Plugins are automatically registered through Python import **"magic"**
 - No straight-forward mechanism to update a plugin while MicroDrop is running
 - All plugins run within single process; **any single plugin can cause
   MicroDrop to crash**

## MicroDrop v2.0 (ZeroMQ-based) plugins ##

To address the short-comings of the existing MicroDrop v1.0 plugins framework,
we are developing a new [ZeroMQ-based plugin framework](https://github.com/wheeler-microfluidics/microdrop/wiki/ZeroMQ-plugin-framework) for MicroDrop v2.0. This framework has to the following **goals**:

 1. Support plugins written in **any language**
 2. [**Process isolation**][1] through a [**multi-process architecture**][mpa]
    (similar to the approach used in the [Chrome browser][mpa]):
      - Run each plugin in a separate process
      - Run main MicroDrop event loop in independent process
 3. **Language agnostic** and **network compatible** plugin **communication**

**Advantages**:

 - The execution environment of each process can be managed completely
   independently as long as all process environments support connection to a
   common network
 - No single plugin process can crash the main MicroDrop process
 - Plugins can be written in any language

**Disadvantages**:

 - Existing MicroDrop v1.0 plugins must be ported to new MicroDrop v2.0 plugin
   format
 - If communicating over a public network, **security** must be addressed

# Current status #

See the [MicroDrop development roadmap](Development-roadmap).

[project-page]: https://github.com/wheeler-microfluidics/microdrop/projects/1
[pyutilib]: https://software.sandia.gov/trac/pyutilib]
[197]: https://github.com/wheeler-microfluidics/microdrop/issues/197
[198]: https://github.com/wheeler-microfluidics/microdrop/issues/198
[199]: https://github.com/wheeler-microfluidics/microdrop/issues/199
[pca]: https://software.sandia.gov/trac/pyutilib/export/1831/pyutilib.component.doc/trunk/doc/plugin/pca.pdf
[trac-ca]: http://trac.edgewall.org/wiki/TracDev/ComponentArchitecture
[zmq]: http://zeromq.org/
[mpa]: https://blog.chromium.org/2008/09/multi-process-architecture.html
[microdrop-current]: https://github.com/wheeler-microfluidics/microdrop/tree/19d4393a26a556ed79b902c12d98c50d23578c5c
[1]: https://en.wikipedia.org/wiki/Process_isolation
[init-plugin]: https://github.com/wheeler-microfluidics/microdrop/tree/46c1c31a2bf3c3d953d35195667ccc1af7df3c04
[dropbots]: http://microfluidics.utoronto.ca/trac/dropbot/wiki/DropBotsInTheWild
[dropbot]: http://microfluidics.utoronto.ca/dropbot/
[opendrop]: http://www.gaudi.ch/GaudiLabs/?page_id=392
[syringe]: https://github.com/sci-bots/syringe-pump-plugin/wiki
[analyst-plugin]: https://github.com/wheeler-microfluidics/analyst_remote_plugin
[analyst]: http://sciex.com/products/software/analyst-software
[chip]: https://getchip.com/pages/chip
[rasp-pi]: https://www.raspberrypi.org/
[nodejs]: https://nodejs.org/en/