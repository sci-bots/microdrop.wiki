# [2017-01-05] #

## Attendees:
 - Michael Connolly
 - Michal Kurdziel
 - Ryan Fobel
 - Christian Fobel

## Topics:
 - WebRTC video (see [#205][i205])
     * Michael discussed some info on Raspberry Pi Video Stream WebRTC (e.g., Janus gateway, etc.)
     * Michal read up on DropBot and MicroDrop documentation and is waiting for Raspberry Pi hardware to arrive to start working on WebRTC video
 - Ryan updated [[Development roadmap]]
     * Added [JupyterLab style labels for issues][i209] to assign categories to roadmap tasks
     * Specific categories that may be of interest are [`Web UI`][Web UI] and [`Linux support`][Linux support]
 - Christian mentioned that [JupyterLab][JupyterLab] has added some documentation for its [plugins][JupyterLab-plugins] and [extensions][JupyterLab-extensions]
     * It would be great to get a hello world JupyterLab extension packaged up as a Conda package
     * See also JupyterLab [extension-builder][jlab-ext-builder]
 - Christian published repository for bundling [`webui.js`][webui.js] javascript library (dependency of [`webui-plugin`][webui-plugin])
     * Christian will work on putting together remaining documentation to build/run `webui-plugin`

[JupyterLab]: https://github.com/jupyterlab/jupyterlab
[JupyterLab-plugins]: http://jupyterlab-tutorial.readthedocs.io/en/latest/plugins.html
[JupyterLab-extensions]: http://jupyterlab-tutorial.readthedocs.io/en/latest/labextensions.html
[jlab-ext-builder]: https://github.com/jupyterlab/extension-builder
[i209]: https://github.com/wheeler-microfluidics/microdrop/issues/209
[i205]: https://github.com/wheeler-microfluidics/microdrop/issues/205
[webui.js]: https://github.com/wheeler-microfluidics/webui.js
[webui-plugin]: https://github.com/wheeler-microfluidics/webui-plugin
[Web UI]: https://github.com/wheeler-microfluidics/microdrop/labels/cat%3AWeb%20UI
[Linux support]: https://github.com/wheeler-microfluidics/microdrop/labels/cat%3ALinux%20support