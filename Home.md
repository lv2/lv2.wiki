Here are some links relating to LV2:

## General
* [LV2 homepage](http://lv2plug.in)
* https://en.wikipedia.org/wiki/LV2

## Communications
* [LV2 Devel mailing-list](https://lists.lv2plug.in/listinfo.cgi/devel-lv2plug.in)
* IRC: #lv2 and #lad on Freenode ([webchat](https://webchat.freenode.net/))

## References
* [Developing](http://lv2plug.in/pages/developing.html)
* [LV2 Specifications](http://lv2plug.in/ns)
* [Filesystem Hierarchy Standard](http://lv2plug.in/pages/filesystem-hierarchy-standard.html)
* [Bundle Definition](http://lv2plug.in/pages/bundle-definition.html)
* [API Reference](http://lv2plug.in/doc/html/)
  * [Modules](http://lv2plug.in/doc/html/modules.html)
  * [Data Structures](http://lv2plug.in/doc/html/annotated.html)
* [Lilv API Reference](https://drobilla.net/docs/lilv/) - a simple yet powerful C API for using LV2 plugins. 
* https://github.com/ewilderj/doap - an XML/RDF vocabulary to describe software projects

## Guides
* [Programming LV2 Plugins](http://lv2plug.in/book) ([alternative layout](http://drobilla.net/files/guide.html))
* [lv2rs-book](https://janonard.github.io/lv2rs-book) - A "translation" of the LV2 Book into Rust
* https://github.com/osamc-lv2-workshop/lv2-workshop - Documentation and code for a workshop on creating LV2 plug-ins by [OSAMC](https://osamc.de/)
* http://ll-plugins.nongnu.org/lv2pftci - warning, slightly outdated
* https://wiki.audacityteam.org/wiki/LV2_Categories

## Code and libraries
### C
* https://gitlab.com/lv2/lv2 - "contains specifications (C headers and Turtle files), documentation generation tools, and example plugins. Building and installation requires only Python 2.6.  Building the documentation requires Doxygen."
* [Suil](https://drobilla.net/software/suil) - a lightweight C library for loading and wrapping LV2 plugin UIs.
* [Sord](https://drobilla.net/software/sord) - a lightweight C library for storing RDF data in memory.
* [Serd](https://drobilla.net/software/serd) - a lightweight C library for RDF syntax which supports reading and writing Turtle, TRiG, NTriples, and NQuads.

### Plugin examples
* [lv2-examples](https://github.com/drobilla/lv2/tree/master/plugins) Official LV2 examples
* [mod-eg-amp](https://github.com/moddevices/mod-plugin-builder/tree/master/plugins/package/eg-amp-lv2/source) Simple amplifier
* [property-example](https://github.com/x42/property_example.lv2) How to use LV2 parameter properties as control values

### C++
* [LVTK](https://lvtoolkit.org) An API for writing LV2 Plugins in C++

### C#
* https://github.com/atsushieno/lilv-sharp - lilv C# binding (very immature) you cannot really generate the sources without fixed lilv.

### Rust
* https://github.com/RustAudio/rust-lv2 - A safe, fast, and ergonomic Rust library to create LV2 plugins for audio processing or synthesis, on any platform.

### Pure
* https://github.com/agraef/pure-lang/tree/master/pure-lilv - provides a Pure module for Lilv

### Further tools
* https://github.com/OpenMusicKontrollers/props.lv2 - Utility header for property based LV2 plugins
* https://github.com/OpenMusicKontrollers/timely.lv2 - Utility header for time-based LV2 plugins
* https://github.com/OpenMusicKontrollers/osc.lv2  Open Sound Control Extension for the LV2 Plugin Specification
* https://github.com/x42/lv2toweb - create xhtml documentation for LV2 plugins
* https://bitbucket.org/agraef/faust-lv2 - LV2 plugin architecture for the Faust programming language
* https://git.open-music-kontrollers.ch/lv2/mephisto.lv2 - a Just-in-Time FAUST compiler embedded in an LV2 plugin
* https://github.com/x37v/pdlv2 - turns pure data patches into lv2 plugins
* [dkbuilder](https://linuxmusicians.com/viewtopic.php?p=102568) - from circuit to LV2 plugin / [simulate a Poweramp](https://linuxmusicians.com/viewtopic.php?f=44&t=19806)

## Hosts, etc
* https://github.com/drobilla/jalv
* https://github.com/falkTX/Carla
* https://github.com/OpenMusicKontrollers/synthpod

## Offline
* [LV2proc](https://naspro.sourceforge.net/applications.html) - a simple command line effect processor using LV2 plugins.
* https://github.com/jeremysalwen/lv2file - a simple program which you can use to apply effects to your audio files.

## LV2 tools
* https://github.com/OpenMusicKontrollers/sherlock.lv2 - visualizing LV2 atom, MIDI and OSC events.
* https://github.com/OpenMusicKontrollers/vm.lv2 - A programmable virtual machine LV2 plugin
* https://github.com/OpenMusicKontrollers/moony.lv2
* https://github.com/OpenMusicKontrollers/orbit.lv2 - LV2 Event Looper
* https://github.com/OpenMusicKontrollers/espressivo.lv2 - LV2 plugin bundle to handle expressive events

## GUI toolkits, etc.
* https://github.com/DISTRHO/DPF - DISTRHO Plugin Framework
  * https://github.com/SpotlightKid/cookiecutter-dpf-effect - cookiecutter project template
* https://github.com/x42/sofd - Simple Open File Dialog for X11 without toolkit

## Testing 
* [Validating LV2 Data](http://lv2plug.in/pages/validating-lv2-data.html)
* https://github.com/jpcima/lv2-plugin-checker
* [lv2lint](https://git.open-music-kontrollers.ch/lv2/lv2lint/about/) - Check whether a given LV2 plugin is up to the specification
* [Torture tester](http://carlh.net/plugins/torture.php) - a program to help with testing of LADSPA and LV2 plugins.
* https://github.com/moddevices/lv2bm - a benchmark tool for LV2 plugins, it was inspired in the lv2bench of lilv utils and the Torture tester
* https://github.com/ventosus/alluis.lv2 - LV2 plugin to test various LV2 UI toolkits
* https://github.com/ventosus/customui.lv2 - Plugin to test custom LV2 UI

## Conversations
LV2 mailing list:
* [plea to plugin UI devs](http://lists.lv2plug.in/pipermail/devel-lv2plug.in/2016-March/001593.html)

Interviews:
* [LV2 1.0 released, what’s next?](https://libregraphicsworld.org/blog/entry/lv2-1-0-released-what-is-next) - interview with drobilla in 2012

## To sort

* https://github.com/Studio-Link/overlay-lv2 - Studio Link - Linux LV2 VoIP/AoIP Plugin