Here are some links relating to LV2:

## General
* [LV2 homepage](http://lv2plug.in)
* https://en.wikipedia.org/wiki/LV2

## Developer and user communications
* [LV2 Devel mailing-list](https://lists.lv2plug.in/listinfo.cgi/devel-lv2plug.in)
* IRC: #lv2, #lad, #lau on Freenode ([webchat](https://webchat.freenode.net/))


## LV2 hosts
* [Jalv](https://github.com/drobilla/jalv) - real-time Jack host which supports MIDI, embedded GUIs, presets, state saving, and other features. There are several Jalv executables: jalv, jalv.gtk, jalv.gtk3, jalv.gtkmm, jalv.qt4, and jalv.qt5.
* [mod-host](https://github.com/moddevices/mod-host) - LV2 host for Jack controllable via socket or command line.
* [Ingen](http://drobilla.net/software/ingen) - a modular audio processing system for Jack and LV2 based systems.
* [Carla](https://github.com/falkTX/Carla) - a fully-featured audio plugin host, with support for many audio drivers, plugin and soundfont formats as well as sessions, MIDI and OSC control.
* [Guitarix](http://guitarix.org/) - a virtual guitar amplifier for Linux running on Jack Audio Connection Kit. It is free as in speech and free as in beer.
* [Synthpod](https://github.com/OpenMusicKontrollers/synthpod) - both LV2 host and plugin, filling the gap between pure textual (e.g. SuperCollider) and pure visual flow (e.g. Pure Data) audio programming paradigms. It can be run as a standalone app and be used as a tool for live performances or general audio and event filtering. Or it can be run as a plugin itself inside another host (or inside itself) to add support for non-linear patching where only strictly linear connections are supported (e.g. as in most DAWs). Patching of audio channels is clickless. 
* [Ardour](https://github.com/Ardour/ardour) - DAW. Record, Edit, and Mix on Linux, macOS and Windows.
* [Qtractor](https://qtractor.sourceforge.io/qtractor-index.html#Intro) - an Audio/MIDI multi-track sequencer application written in C++ with the Qt framework.
* [Audacity](https://sourceforge.net/projects/audacity/)
* [Harrison-Mixbus](https://harrisonconsoles.com/site/mixbus.html)
* [gsequencer](https://github.com/gsequencer/gsequencer/blob/de9d0c3a46b4f3b8da901a0508ba2cd50d0d7728/ags/plugin/ags_lv2_manager.c) - Advanced Gtk+ Sequencer, play, capture and create music, with MIDI, piano roll, automation and wave form editor, sampler, soundfonts and virtual instruments.
* [ecasound](https://ecasound.seul.org/ecasound/Documentation/examples.html#lv2)
* https://github.com/adsr/lv2h
* https://github.com/x42/robtk/blob/master/jackwrap.c

## Offline processing
* [lv2apply](http://drobilla.net/man/lv2apply.1.html) - apply an LV2 plugin to an audio file
* [LV2proc](https://naspro.sourceforge.net/applications.html) - a simple command line effect processor using LV2 plugins.
* [lv2file](https://github.com/jeremysalwen/lv2file) - a simple program which you can use to apply effects to your audio files.

## Tools
* [lv2info](http://drobilla.net/man/lv2info.1.html) - print information about an installed LV2 plugin
* [lv2ls](http://drobilla.net/man/lv2ls.1.html) - list all installed LV2 plugins


## Specifications
* [Developing](http://lv2plug.in/pages/developing.html)
* [LV2 Specifications](http://lv2plug.in/ns)
* [Filesystem Hierarchy Standard](http://lv2plug.in/pages/filesystem-hierarchy-standard.html) - the standard locations where LV2 data should be installed
  * [LV2 Bundle](http://lv2plug.in/pages/bundle-definition.html) - a directory containing the file manifest.ttl at the top level, which is written in Turtle.
* [API Reference](http://lv2plug.in/doc/html/)
  * [Modules](http://lv2plug.in/doc/html/modules.html) - list of all LV2 Modules
  * [Data Structures](http://lv2plug.in/doc/html/annotated.html) - list of data structures with brief descriptions
  * [Date Fields](http://lv2plug.in/doc/html/functions.html) - list of struct and union fields with links to the struct/union documentation for each field
  * [File List](http://lv2plug.in/doc/html/files.html) - a list and descriptions of files
* https://wiki.audacityteam.org/wiki/LV2_Categories
* https://github.com/ewilderj/doap - an XML/RDF vocabulary to describe software projects

## Libraries
### C
* [LV2](https://gitlab.com/lv2/lv2) - "contains specifications (C headers and Turtle files), documentation generation tools, and example plugins. Building and installation requires only Python 2.6.  Building the documentation requires Doxygen."
* [Lilv](http://drobilla.net/software/lilv)
  * [Lilv API Reference](https://drobilla.net/docs/lilv/) - a simple yet powerful C API for using LV2 plugins.
  * [Lilv Python Reference](http://drobilla.net/docs/lilv/python/) - Python interface.
* [Suil](https://drobilla.net/software/suil) - a lightweight C library for loading and wrapping LV2 plugin UIs.
* [Sord](https://drobilla.net/software/sord) - a lightweight C library for storing RDF data in memory.
* [Serd](https://drobilla.net/software/serd) - a lightweight C library for RDF syntax which supports reading and writing Turtle, TRiG, NTriples, and NQuads.
* [props.lv2](https://github.com/OpenMusicKontrollers/props.lv2) - Utility header for property based LV2 plugins
* [timely.lv2](https://github.com/OpenMusicKontrollers/timely.lv2) - Utility header for time-based LV2 plugins

### C++
* [LVTK](https://lvtoolkit.org) An API for writing LV2 Plugins in C++

### C#
* https://github.com/atsushieno/lilv-sharp - lilv C# binding (very immature) you cannot really generate the sources without fixed lilv.

### Rust
* https://github.com/RustAudio/rust-lv2 - A safe, fast, and ergonomic Rust library to create LV2 plugins for audio processing or synthesis, on any platform.

### Pure
* https://github.com/agraef/pure-lang/tree/master/pure-lilv - provides a Pure module for Lilv

## GUI toolkits, etc.
* http://lv2plug.in/ns/extensions/ui
* LV2 mailing list: [plea to plugin UI devs](http://lists.lv2plug.in/pipermail/devel-lv2plug.in/2016-March/001593.html)
* https://drobilla.net/software/pugl - a minimal portable API for OpenGL GUIs
* https://github.com/x42/sofd - Simple Open File Dialog for X11 without toolkit
* https://github.com/samhocevar/portable-file-dialogs - Portable GUI dialogs library, C++11, single-header
* https://github.com/brummer10/Xputty - A damn tiny abstraction Layer to create X11 window/widgets with cairo surfaces

## Frameworks
* [DPF](https://github.com/DISTRHO/DPF) - DISTRHO Plugin Framework
  * https://github.com/DISTRHO/DPF-Plugins/tree/master/plugins
  * https://github.com/DISTRHO/DISTRHO-Ports/tree/master/ports
  * https://github.com/DISTRHO/DISTRHO-Ports-Extra/tree/master/ports
  * https://github.com/SpotlightKid/cookiecutter-dpf-effect - cookiecutter project template
* [Dplug](https://github.com/AuburnSounds/Dplug/issues/307) - Make audio plug-ins with D (support VST2 / VST3 / AU / AAX / LV2, macOS/Windows/Linux)
* https://bitbucket.org/agraef/faust-lv2 - LV2 plugin architecture for the Faust programming language
* https://git.open-music-kontrollers.ch/lv2/mephisto.lv2 - a Just-in-Time FAUST compiler embedded in an LV2 plugin
* https://github.com/x37v/pdlv2 - turns Pure Data patches into lv2 plugins
* [dkbuilder](https://linuxmusicians.com/viewtopic.php?p=102568) - from circuit to LV2 plugin / [simulate a Poweramp](https://linuxmusicians.com/viewtopic.php?f=44&t=19806)
* [JUCE](https://github.com/DISTRHO/juce) - fork but [no official support](https://github.com/WeAreROLI/JUCE/issues/123) :/

## LV2 tools
* https://github.com/OpenMusicKontrollers/vm.lv2 - A programmable virtual machine LV2 plugin
* https://github.com/OpenMusicKontrollers/moony.lv2 - Realtime Lua as programmable glue in LV2.
* https://github.com/OpenMusicKontrollers/orbit.lv2 - LV2 Event Looper
* https://github.com/OpenMusicKontrollers/espressivo.lv2 - LV2 plugin bundle to handle expressive events


## Guides
* [Programming LV2 Plugins](http://lv2plug.in/book) ([alternative layout](http://drobilla.net/files/guide.html)) - "This is a series of well-documented example plugins that demonstrate the various features of LV2. Starting with the most basic plugin possible, each adds new functionality and explains the features used from a high level perspective."
* [lv2rs-book](https://janonard.github.io/lv2rs-book) - A "translation" of the LV2 Book into Rust
* https://github.com/osamc-lv2-workshop/lv2-workshop - Documentation and code for a workshop on creating LV2 plug-ins by [OSAMC](https://osamc.de/)
* http://ll-plugins.nongnu.org/lv2pftci - warning, slightly outdated

## Example code
* [lv2-examples](https://github.com/drobilla/lv2/tree/master/plugins) - Official LV2 examples
* [mod-eg-amp](https://github.com/moddevices/mod-plugin-builder/tree/master/plugins/package/eg-amp-lv2/source) - Simple amplifier
* [property-example](https://github.com/x42/property_example.lv2) - How to use LV2 parameter properties as control values
* https://wiki.linuxaudio.org/apps/all/lv2
* https://wiki.thingsandstuff.org/Effects etc.
* https://github.com/brummer10/screcord.lv2 - a LV2 capture plugin


## Testing
* https://github.com/OpenMusicKontrollers/sherlock.lv2 - visualizing LV2 atom, MIDI and OSC events.
* [Validating LV2 Data](http://lv2plug.in/pages/validating-lv2-data.html)
* https://github.com/jpcima/lv2-plugin-checker
* [lv2lint](https://git.open-music-kontrollers.ch/lv2/lv2lint/about/) - Check whether a given LV2 plugin is up to the specification
* [Torture tester](http://carlh.net/plugins/torture.php) - a program to help with testing of LADSPA and LV2 plugins.
* https://github.com/moddevices/lv2bm - a benchmark tool for LV2 plugins, it was inspired in the lv2bench of lilv utils and the Torture tester
* https://github.com/ventosus/alluis.lv2 - LV2 plugin to test various LV2 UI toolkits
* https://github.com/ventosus/customui.lv2 - Plugin to test custom LV2 UI
* https://github.com/drobilla/glamp.lv2 - LV2 plugin for testing GLFW UIs (pugl)


## Further tools
* https://github.com/OpenMusicKontrollers/osc.lv2 - Open Sound Control Extension for the LV2 Plugin Specification
* https://github.com/x42/lv2toweb - create XHTML documentation for LV2 plugins


## Further information
### Interviews
* [LV2 1.0 released, what’s next?](https://libregraphicsworld.org/blog/entry/lv2-1-0-released-what-is-next) - interview with drobilla in 2012


### To sort
* https://github.com/Studio-Link/overlay-lv2 - Studio Link - Linux LV2 VoIP/AoIP Plugin