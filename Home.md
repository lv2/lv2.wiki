# Overview 
**LV2** is a platform-agnostic [Free Software](https://www.gnu.org/philosophy/free-sw.html) plugin specification with a liberal [license](https://opensource.org/licenses/ISC). It defines a minimal yet extensible C API for plugin code and a format for plugin "bundles". LV2 separates static semantic metadata from code, so information about installed plugins can be discovered without loading any modules or executing any third-party code. A property-centric design combined with audio, control, "control voltage" (audio-rate control), and event message (MIDI/OSC/control/GUI/etc.) ports for plugin control from UIs, other code or the outside world. Extensibility allows almost any feature to be possible within LV2.

"LV2 is what I call a 'click' technology (like LISP or RDF), it seems insane until it "clicks" and you get it. You really need that little enlightenment experience to be able to work with it well (and especially to be able to work on it)."  --[drobilla.net : Writing an LV2 Book](https://drobilla.net/2012/11/29/writing-an-lv2-book.html)

* [LV2 homepage](http://lv2plug.in)
  * [Why LV2?](http://lv2plug.in/pages/why-lv2.html) - outline and overview of LV2 benefits
* [LV2](https://en.wikipedia.org/wiki/LV2) - Wikipedia
* [Open-Source Audio Plug-In Formats: LV2](https://www.youtube.com/watch?v=Ulks8T6z6BU&t=205s) - quick overview video by unfa.
* [Sonoj 2018: Plugin Formats: An explanation of various formats and why they exist](https://youtu.be/1DJ5aEU-JkA?t=2358) - longer overview video by falkTX.
* [LV2 Achievement of GMPI Requirements](https://lv2plug.in/gmpi.html)
* [drobilla.net : LV2: The good, bad, and ugly](https://drobilla.net/2019/11/11/lv2-the-good-bad-and-ugly.html) - Nov 11 2019
* [drobilla.net : Cleaning Up the LV2 Extension Mess](http://drobilla.net/2019/11/13/cleaning-up-the-lv2-extension-mess.html) - Nov 15 2019

This is page is a WIP overview of the LV2 standards, bundles and tools available. Beware; some sections are stubs with order and formatting to be revised. If you have some information or a link worth listing, or something is in the wrong section, please do make a change. For convenience, check out the [GitHub ToC UserScript](https://github.com/Mottie/GitHub-userscripts/blob/master/github-toc.user.js) to auto-generate a menu.

# Communications
* [LV2 Devel mailing-list](http://lists.lv2plug.in/listinfo.cgi/devel-lv2plug.in)
* IRC: #lv2, #lad, #lau, #jack, #linuxmusicians, #opensourcemusicians on Freenode ([webchat](https://webchat.freenode.net/))
* Forum: [LinuxMusicians.com](https://linuxmusicians.com/viewforum.php?f=48)

# Development
* [Developing](http://lv2plug.in/pages/developing.html)
* [harryhaaren: Writing LV2 plugins : An LV2 Overview](http://harryhaaren.blogspot.com/2012/06/writing-lv2-plugins-lv2-overview.html)
* [MOD: Create LV2 Plugin Series (Part 1)](https://www.moddevices.com/blog/2016/09/08/create-lv2-plugin-part-1)
* https://wiki.moddevices.com/wiki/How_To_Build_and_Deploy_LV2_Plugin_to_MOD_Duo
* http://ll-plugins.nongnu.org/lv2pftci - slightly outdated though still informative
* [LV2オーディオプラグイン開発ガイド](https://techbookfest.org/product/4717055745982464?productVariantID=5138645702934528) - book in Japanese by [Atsushi Eno](https://github.com/atsushieno)

See also the [frameworks](#frameworks) section.

## Example code
* [Programming LV2 Plugins](http://lv2plug.in/book) ([alternative layout](http://drobilla.net/files/guide.html)) - "This is a series of well-documented example plugins that demonstrate the various features of LV2. Starting with the most basic plugin possible, each adds new functionality and explains the features used from a high level perspective." ([rust-lv2](https://rustaudio.github.io/rust-lv2/) - A "translation" of the LV2 Book into Rust.)
  * [lv2-examples](https://gitlab.com/lv2/lv2/-/tree/master/plugins) - Official LV2 examples.
  * [eg-amp.lv2](https://gitlab.com/lv2/lv2/tree/master/plugins/eg-amp.lv2) - Simple example of a basic LV2 plugin with no additional features.
    * https://github.com/badosu/BadAmp - Implementation of the LV2 amp plugin at LV2 Book. Many different GUIs are implemented, the idea is to compare the different GUI implementations for each toolkit.
    * [mod-eg-amp-dpf](https://github.com/moddevices/mod-plugin-builder/tree/master/plugins/package/eg-amp-dpf) - UI for eg-amp using DPF.
    * https://github.com/lvtk/eg-amp-goui.lv2 - UI for eg-amp written in Go.
  * [eg-midigate.lv2](https://gitlab.com/lv2/lv2/tree/master/plugins/eg-midigate.lv2) - MIDI input and control of audio, with options and readable labels.
  * [eg-fifths.lv2](https://gitlab.com/lv2/lv2/tree/master/plugins/eg-fifths.lv2) - Simple MIDI event reading and writing.
  * [eg-metro.lv2](https://gitlab.com/lv2/lv2/tree/master/plugins/eg-metro.lv2) - Demonstrates tempo synchronisation by clicking on every beat.
  * [eg-params.lv2](https://gitlab.com/lv2/lv2/tree/master/plugins/eg-params.lv2) - Basic mechanism for parameters and control port state.
  * [eg-sampler.lv2](https://gitlab.com/lv2/lv2/tree/master/plugins/eg-sampler.lv2) - Loads a .wav file and plays it on a MIDI node input event.
  * [eg-scope.lv2](https://gitlab.com/lv2/lv2/tree/master/plugins/eg-scope.lv2) - Waveform of an incoming audio signal using Cairo GUI.
* https://github.com/osamc-lv2-workshop/lv2-workshop - Documentation and C++ code for a workshop on creating LV2 plug-ins by [OSAMC](https://osamc.de/).
  * https://github.com/osamc-lv2-workshop/simplegain - A simple audio volume gain plugin
  * https://github.com/osamc-lv2-workshop/simpledelay - A simple audio delay with feedback.
  * https://github.com/osamc-lv2-workshop/simplesaw - An example plugin producing a sawtooth wave.
  * https://github.com/osamc-lv2-workshop/simplesynth - A simple sawtooth wave synthesizer.
  * https://github.com/osamc-lv2-workshop/faustsimplesynth - A simple sawtooth wave synthesizer implemented in Faust.
  * https://github.com/osamc-lv2-workshop/simplefmsynth - A simple 2-Op FM synthesizer plugin.
* https://github.com/SpotlightKid/faustfilters - Virtual-analog filters from the FAUST standard library packaged as multi-format plugins via DPF.
* [mod-lv2-examples](https://github.com/moddevices/mod-lv2-examples) - MOD examples.
* [mod-eg-synth-dpf](https://github.com/moddevices/mod-plugin-builder/tree/master/plugins/package/eg-synth-dpf)
* [property-example](https://github.com/x42/property_example.lv2) - How to use LV2 parameter properties as control values.
* https://github.com/YruamaLairba/yru-simple-LV2-C - Simple-echo, simple-tremolo, simple-flanger in C.
* https://gitlab.com/ColinKinloch/simple.lv2 - Simple set of LV2 plugins in C.
* https://gitlab.com/gabrbedd/lv2-amp-example-c
* https://gitlab.com/gabrbedd/lv2-amp-example-cpp
* https://gitlab.com/gabrbedd/lv2-sampler-example
* https://gitlab.com/stazed/lv2-example - An example C++ LV2 for testing.
* https://github.com/YruamaLairba/rust-lv2-more-examples - Examples showing how to use the rust-lv2 framework.
* https://github.com/YruamaLairba/yru-rust-lv2-plugins - Personal plugin realisation using the rust-lv2 framework.
* https://github.com/oswald2/lv2plugins - Some plugins in LV2 format for Linux, for learning the Rust language.
* https://github.com/ul/simple-amplifier - A very simple example of LV2 plugin built in Zig.

# Specifications
* [LV2 Specifications](http://lv2plug.in/ns) / [Modules API Reference](http://lv2plug.in/doc/html/modules.html) - Reference Documentation for each module/extension.
  * [LV2](https://gitlab.com/lv2/lv2) - git repo, "contains specifications (C headers and Turtle files), documentation generation tools, and example plugins."
  * [File List](http://lv2plug.in/doc/html/files.html) - list and descriptions of header files.
  * [lv2specgen](https://gitlab.com/lv2/lv2/tree/master/lv2specgen) - a documentation generator for LV2 specifications.
* [Data Structures](http://lv2plug.in/doc/html/annotated.html) - list of data structures with brief descriptions.
* [Data Fields](http://lv2plug.in/doc/html/functions.html) - list of struct and union fields with links to the struct/union documentation for each field.

## Core
* **[LV2 Core](http://lv2plug.in/ns/lv2core)** - the main LV2 specification document.
  * [LV2 Core API](https://lv2plug.in/doc/html/group__lv2core.html) / [lv2core.ttl](https://gitlab.com/lv2/lv2/blob/master/lv2/core/lv2core.ttl) / [lv2core.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/core/lv2core.meta.ttl)

LV2 is an interface for writing audio processors, or "plugins", in C/C++ which can be dynamically loaded into many applications, or "hosts". This "core" specification is simple and minimal, but is designed so that "extensions" can be defined to add more advanced features, making it possible to implement nearly any feature imaginable.

The "core" API of LV2, [lv2.h](https://gitlab.com/lv2/lv2/-/blob/master/lv2/core/lv2.h), is a simple C header with the basic methods typical to audio plugins.

An LV2 plugin library is suitable for dynamic loading (e.g. via dlopen()) and provides one or more plugin descriptors via lv2_descriptor() or lv2_lib_descriptor(). These can be instantiated to create plugin "instances", which can be run directly on data or connected together to perform advanced signal processing tasks.

### Bundles
* [LV2 Bundle](http://lv2plug.in/pages/bundle-definition.html) - a directory containing the file manifest.ttl at the top level, which is written in Turtle.
* [Filesystem Hierarchy Standard](http://lv2plug.in/pages/filesystem-hierarchy-standard.html) - the standard locations where LV2 data should be installed.

LV2 maintains a strong distinction between "code" and "data". Plugin code is in a shared library, while data is in a companion data file written in Turtle. Code, data, and any other resources (e.g. waveforms) are shipped together in a "bundle" directory. The code contains only the executable portions of the plugin which inherently must be written in code. All other data is provided in the data file(s). This makes plugin data flexible and extensible, and allows the host to do everything but run the plugin without loading or executing any code. Among other advantages, this makes hosts more robust (broken plugins can't crash a host during discovery) and allows generic tools and non-C programs to work with LV2 data. LV2 itself and extensions are distributed in a similar way.

### Turtle metadata
RDF is a very simple yet powerful way to codify information about data and its relations. A chunk of RDF data is essentially an edge-labelled directed [graph database](https://www.zdnet.com/article/graph-databases-and-rdf-its-a-family-affair/). RDF is only an abstract data model, it doesn't have any one particular syntax for text representations. A modern way of representing RDF is the Turtle syntax, and LV2 plugins use this to stores metadata files ending .ttl. The primary data for an LV2 bundle is be in a file called manifest.ttl though further .ttl files can be referenced.

"The main usefulness [of Turtle] for LV2 is within the host. You can easily/quickly find all the plugins with some particular kind of input port and so on." --drobilla

* [W3C RDF Primer — Turtle version](https://www.w3.org/2007/02/turtle/primer)
* [RDF and Turtle Serialization](https://www.youtube.com/watch?v=M2Nqr8VIzS8&list=PLoOmvuyo5UAcBXlhTti7kzetSsi1PpJGR&index=9) - 15m syntax overview video.
* [Wikipedia: Turtle (syntax)](https://en.wikipedia.org/wiki/Turtle_(syntax))
* [RDF 1.1 Turtle - Terse RDF Triple Language](https://www.w3.org/TeamSubmission/turtle) - full specification,
W3C Recommendation, 25 February 2014
* [schemas.lv2](https://gitlab.com/lv2/lv2/tree/master/schemas.lv2) - third-party vocabularies used in the LV2 specifications.

In the example below, first the lv2 and [doap](https://en.wikipedia.org/wiki/DOAP) ontology prefix/namespaces are declared. Next, every plugin must have its own URI. Then the 4 following lines declare that this resource is of the type lv2:Plugin, has a shared library with the filename silence.so, is known under the name Silence and is licensed under the GNU GPL. These 4 properties are mandatory for an LV2 plugin - if a plugin does not have all of them a host might not load it.

```
@prefix lv2:  <http://lv2plug.in/ns/lv2core#>.
@prefix doap: <http://usefulinc.com/ns/doap#>.

<http://ll-plugins.nongnu.org/lv2/lv2pftci/silence>
  a lv2:Plugin;
  lv2:binary <silence.so>;
  doap:name "Silence";
  doap:license <http://usefulinc.com/doap/licenses/gpl>;
  rdfs:comment "This is an example plugin that includes an example plugin description."
 
  lv2:port [
    a lv2:AudioPort, lv2:OutputPort;
    lv2:index 0;
    lv2:symbol "output";
    lv2:name "Output";
  ].
```

The rest of the file describes the plugin's input and output ports. The plugin only above has one single port with the name Output, the symbol output, the index 0 and the types lv2:AudioPort and lv2:OutputPort. Every port must have all these properties, with the rest of the file describing the plugin's input and output ports. Every port symbol must be unique and a valid C identifier, and the indices must start at 0 and be contiguous - you can't have a port with index 4 unless you also have ports with indices 3, 2, 1 and 0. The indices will be used in the shared library to identify the ports.

If the manifest.ttl file contain a lot of data this can be very slow. So instead, we can just have the bare minimum in manifest.ttl - the triple `<http://ll-plugins.nongnu.org/lv2/lv2pftci/stereopanner> a lv2:Plugin`, so the host knows that this bundle contains that plugin, and a reference to another RDF file that the host can load if it wants to know more about that plugin.

Classes:
* Specification
* Markdown
* PluginBase
  * Plugin
    * DelayPlugin
      * ReverbPlugin
    * DistortionPlugin
      * WaveshaperPlugin
    * DynamicsPlugin
      * AmplifierPlugin
      * CompressorPlugin
      * EnvelopePlugin
      * ExpanderPlugin
      * GatePlugin
      * LimiterPlugin
    * FilterPlugin
      * AllpassPlugin
      * BandpassPlugin
      * CombPlugin
      * EQPlugin
        * MultiEQPlugin
        * ParaEQPlugin
      * HighpassPlugin
      * LowpassPlugin
    * GeneratorPlugin
      * ConstantPlugin
      * InstrumentPlugin
      * OscillatorPlugin
    * MIDIPlugin
      * ModulatorPlugin
      * ChorusPlugin
      * FlangerPlugin
      * PhaserPlugin
    * ReverbPlugin
    * SimulatorPlugin
      * ReverbPlugin
    * SpatialPlugin
    * SpectralPlugin
      * PitchPlugin
    * UtilityPlugin
    * AnalyserPlugin
    * ConverterPlugin
    * FunctionPlugin
    * MixerPlugin
* PortBase
  * Port
    * InputPort
    * OutputPort
    * ControlPort
    * AudioPort
    * CVPort
  * PortProperty
* Symbol
* Designation
  * Channel
  * Parameter
* Point
  * ScalePoint
* Feature
* ExtensionData

Properties:
* documentation
* port
* project
* prototype
* minorVersion
* microVersion
* binary
* appliesTo
* index
* symbol
* name
* shortName
* designation
* latency
* freeWheeling
* enabled
* scalePoint
* default
* minimum
* maximum
* optionalFeature
* requiredFeature
* extensionData
* portProperty

Instances:
* isLive
* inPlaceBroken
* hardRTCapable
* connectionOptional
* reportsLatency
* toggled
* sampleRate
* integer
* enumeration
* isSideChain
* control

### Translation
Turtle has a syntax for translating values, an example of which can be seen in the 
[noise-repellent ttl](https://github.com/lucianodato/noise-repellent/blob/master/lv2ttl/nrepel.ttl);

```
  doap:name "Noise repellent",
    "Repelente de ruido"@es ,
    "Répulseur de bruit"@fr ;
```

### URI and versioning
A plugin URI is a unique reference to the "form" of ports and abilities that plugin provides. All plugin versions with the same URI are compatible by definition. Replacing a resource with a newer version of that resource MUST NOT break anything. If a change violates this rule, then the URI of the resource (which serves as the major version) MUST be changed.


### Binaries
```
  lv2:binary <silence.so>;
```

The lv2:binary value of an lv2:Plugin MUST be noted in the bundle's manifest.ttl file and MUST be a URI that resolves to a shared library object containing the lv2_descriptor() or lv2_lib_descriptor() function.

This property may be used similarly by extensions to relate other resources to their implementations.

If multiple binary files are declared, suggested host behaviour is to try and execute each in turn, though this is not official.


## Ports
Plugins communicate via "ports", which can transmit any type of data. Data is processed by first "connecting" each port to a buffer, then repeatedly calling a plugin's run() method to process blocks of data.

All LV2 port descriptions MUST have a `rdf:type` that is one of:
* `lv2:Port`
* `lv2:InputPort`
* `lv2:OutputPort`.

Additionally there MUST be at least one other `rdf:type` which more precisely describes type of the port:

`displayPriority` - Indicates how important a port is to controlling the plugin.

### Control
A `lv2:ControlPort` is connected to a pointer to a single value of C type float. This value is fixed and valid for the duration of the call to run(). Thus the "control rate" is determined by the block size, which is controlled by the host (and not necessarily constant).

### Audio
`lv2:AudioPort` - Ports of this type will be connected to an array of length sample_count with elements of C type float.

Audio ports contain arrays with one float element per sample, allowing a block of audio to be processed in a single call to run(). 

```
  lv2:port [
    a lv2:AudioPort, lv2:InputPort;
    lv2:index 4;
    lv2:symbol "input_4";
    lv2:name "Mixer Channel 4";
  ].
```

### CV
A `lv2:CVPort` port has the same buffer format as an lv2:AudioPort, except the buffer represents audio-rate control data rather than audio. This is to be used for modular synthesis and automation.

Like an lv2:ControlPort, a CVPort SHOULD have properties describing its value (e.g. lv2:minimum, lv2:maximum, and lv2:default), and may be presented to the user as a control.

It is generally safe to connect an audio output to a CV input, but not vice versa. Hosts SHOULD take care to prevent data from a CVPort port from being routed to speakers.

AMS LV2 modules use between 0 and 1 and -1 and 1. MOD Devices LV2 modules use a range from up to 10 and down to -10.

The [MOD Devices vocabulary](http://moddevices.com/ns/mod/#CVPort) notes it's requirements: "Ports with the type mod:CVPort MUST define their minimum and maximum values. and those need to be within the possible 3 cases: - Unipolar mode (minimum: -10, maximum: 0), Bipolar mode (minimum: -5, maximum: +5), + Unipolar mode (minimum: 0, maximum: +10).

A unit can also be noted for hosts to optionally display or calculate with.

```
  lv2:port [
    a lv2:CVPort, lv2:InputPort;
    lv2:index 1;
    lv2:symbol "osc1_freq";
    lv2:name "Osc A Freq";
	lv2:maximum "0"
    lv2:maximum "20000"
    units:unit   units:hz
  ].
```

* [LinuxMusicians.com: On JACK/LV2 CV](https://linuxmusicians.com/viewtopic.php?f=1&t=20701) - forum post regarding the CV port type etc.

### Atom
`lv2:AtomPort` - contains an Sequence of Atoms for control, UI, and sample accurate event communication, such as MIDI.

* **[Atom](http://lv2plug.in/ns/ext/atom)** - specification document for a generic value container and several data types.
  * [Atom API](https://lv2plug.in/doc/html/group__atom.html) / [atom.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/atom/atom.ttl) / [atom.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/atom/atom.meta.ttl)
  * [LAC 2014: Video: "LV2 Atoms: A Data Model for Real-Time Audio Plugins" by David Robillard](http://lac.linuxaudio.org/2014/video.php?id=24&h=720)
  * [LV2 Atoms: A Data Model for Real-Time Audio Plugins](http://lac.linuxaudio.org/2014/papers/31.pdf) - PDF
  * [drobilla.net : LV2 atom and state serialisation](https://drobilla.net/2012/02/23/lv2-atom-and-state-serialisatio.html)
  * [harryhaaren: LV2 and Atom communication](http://harryhaaren.blogspot.com/2013/02/lv2-and-atom-communication.html)

An Atom is a simple generic data container for holding any type of Plain Old Data (POD). An Atom can contain simple primitive types like integers, floating point numbers, and strings; as well as structured data like lists and dictionary-like "Objects". Since Atoms are POD, they can be easily copied (e.g. using memcpy) anywhere and are suitable for use in real-time code.

Every atom starts with an LV2_Atom header, followed by the contents. This allows code to process atoms without requiring special code for every type of data. For example, plugins that mutually understand a type can be used together in a host that does not understand that type, because the host is only required to copy atoms, not interpret their contents. Similarly, plugins (such as routers, delays, or data structures) can meaningfully process atoms of a type unknown to them.

Atoms should be used anywhere values of various types must be stored or transmitted. The port type AtomPort can be used to transmit atoms via ports. An AtomPort that contains an Sequence can be used for sample accurate event communication, such as MIDI, and replaces the earlier event extension.

Classes
* Atom
  * Chunk
  * String
    * URI
    * Path
  * URID
  * Vector
    * Sound
  * Tuple
  * Property
  * Object
    * Blank
    * Resource
  * Literal
  * Bool
  * Number
    * Double
    * Float
    * Int
    * Long
  * Sequence
* AtomPort
* Event

Properties:
* cType
* bufferType
* supports
* beatTime
* frameTime
* childType

Instances:
* atomTransfer
* eventTransfer

Here is an example of an Atom that contains every currently defined Atom type, serialised to Turtle by sratom:

```
[]
    rdf:value [
        a eg:Object ;
        eg:one "1"^^xsd:int ;
        eg:two "2"^^xsd:long ;
        eg:three "3.0"^^xsd:float ;
        eg:four "4.0"^^xsd:double ;
        eg:true true ;
        eg:false false ;
        eg:path </foo/bar> ;
        eg:uri eg:value ;
        eg:urid eg:value ;
        eg:string "hello" ;
        eg:langlit "bonjour"@fra ;
        eg:typelit "value"^^eg:Type ;
        eg:blank [
            a eg:Object ;
        ] ;
        eg:tuple [
            a atom:Tuple ;
            rdf:value (
                "foo"
                true
            ) ;
        ] ;
        eg:vector [
            a atom:Vector ;
            rdf:value (
                "1"^^xsd:int
                "2"^^xsd:int
                "3"^^xsd:int
                "4"^^xsd:int
            ) ;
        ] ;
  ].
```

Examples of AtomSequences for plugin <-> UI communication:
* EQ10Q equalizer
* x42 Sisco oscilliscope

Tools and guides:
* [forge.h](http://lv2plug.in/doc/html/forge_8h.html)
* [util.h](http://lv2plug.in/doc/html/util_8h.html)
* [Sratom](http://drobilla.net/software/sratom) - a library for serialising LV2 atoms to and from RDF/Turtle.
* [OMK ser_atom.lv2](https://gitlab.com/OpenMusicKontrollers/ser_atom.lv2) - general purpose LV2 atom forge serializer.
* [OMK netatom.lv2](https://gitlab.com/OpenMusicKontrollers/netatom.lv2) - utility header for (de)serializing LV2 atoms in binary form.
* [LV2 forge and Tempo syncronization](http://mountainbikesandtrombones.blogspot.com/2014/01/lv2-forge-and-tempo-syncronization-or.html)

####  MIDI
* **[MIDI](http://lv2plug.in/ns/ext/midi)** - normalised definition of raw MIDI.
  * [MIDI API](https://lv2plug.in/doc/html/group__midi.html) / [midi.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/midi/midi.ttl) / [midi.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/midi/midi.meta.ttl)

"This specification defines a data type for a MIDI message, midi:MidiEvent, which is normalised for fast and convenient real-time processing. MIDI is the "Musical Instrument Digital Interface", a ubiquitous binary standard for controlling digital music devices. For plugins that process MIDI (or other situations where MIDI is sent via a generic transport) the main type defined here, midi:MidiEvent, can be mapped to an integer and used as the type of an LV2 Atom or Event. This specification also defines a complete human and machine readable description of the MIDI standard (except for standard controller numbers). These descriptions are detailed enough to express any MIDI message as properties."

Classes:
* Chunk
* HexByte
* MidiEvent
  * SystemMessage
    * SystemCommon
      * QuarterFrame
      * SongPosition
      * SongSelect
      * TuneRequest
    * SystemExclusive
    * SystemRealtime
      * ActiveSense
      * Clock
      * Continue
      * Reset
      * Start
      * Stop
    * VoiceMessage
      * Aftertouch
      * Bender
      * ChannelPressure
    * Controller
      * NoteOff
      * NoteOn
      * ProgramChange

Properties:
* benderValue
* binding
* byteNumber
* channel
* chunk
* controllerNumber
* controllerValue
* noteNumber
* pressure
* programNumber
* property
* songNumber
* songPosition
* status
* statusMask
* velocity

Here is an example of MIDI atoms, serialised to Turtle by sratom:

```
[]
    rdf:value [
        eg:seq [
            a atom:Sequence ;
            rdf:value (
                [
                    atom:frameTime 1 ;
                    rdf:value "901A01"^^midi:MidiEvent ;
                ] [
                    atom:frameTime 3 ;
                    rdf:value "902B02"^^midi:MidiEvent ;
                ]
            ) ;
        ] ;
    ] .
```
####  MIDI 2.0
* https://github.com/atsushieno/lv2-midi2 - "experimental attempt to extend LV2 to add support for MIDI 2.0, which would look like existing MIDI 1.0 support through Atom. There is not of much implementation within this extension feature itself. It resembles how the existing MIDI 1.0 support is done. In LV2, most of the existing work (packet processing) is done through LV2 Atom API. So far I have imported my cmidi2 library (which is also experimental UMP processing library) to make it possible for LV2 developers."

#### OSC
* [osc.lv2](https://gitlab.com/OpenMusicKontrollers/osc.lv2) - Open Sound Control Extension for the LV2 Plugin Specification.
* [eteroj.lv2](https://open-music-kontrollers.ch/lv2/eteroj/#) - Open Sound Control inside LV2 plugin graphs

#### Patch
* **[Patch](http://lv2plug.in/ns/ext/patch)** - vocabulary defining messages used to access and manipulate properties.
  * [Patch API](https://lv2plug.in/doc/html/group__patch.html) / [patch.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/patch/patch.ttl) / [patch.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/patch/patch.meta.ttl)

"This vocabulary defines messages which can be used to access and manipulate properties. It is designed to provide a dynamic control interface for LV2 plugins, but is useful in many contexts. The main feature of this design is that the messages themselves are described in the same format as the data they work with. In particular, messages can be serialised as a binary Object or in Turtle (or any other RDF serialisation).

"The idea behind using a property-based interface for control is to prevent an an explosion of message types. Instead of a custom message for each action, control is achieved via manipulating properties (which are likely already defined for other reasons). Note, however, that this is purely conceptual; there is no requirement that the receiver actually implement a store of resources with properties.

"For example, consider an object that can blink. Rather than define a specific interface to control this (e.g. obj.start_blinking(); obj.stop_blinking()), set a "blinking" property to true or false (e.g. obj.set(blinking, true)) to achieve the desired behaviour. One benefit of this approach is that a persistent state model is available "for free": simply serialise the "blinking" property.

"This specification is strictly metadata and does not define any binary mechanism, though it can be completely expressed by standard types in the LV2 Atom extension. Thus, hosts can be expected to be capable of transmitting it between plugins, or between a plugin and its UI, making it a good choice for advanced plugin control."

Classes:
* Message
  * Request
  * Copy
  * Delete
  * Get
  * Insert
  * Move
  * Patch
  * Put
  * Set
* Response
   * Ack
   * Error
	
Properties:
* accept
* add
* body
* context
* destination
* property
* readable
* remove
* request
* sequenceNumber
* subject
* value
* writable
	
Instances:
* wildcard

For example, if a plugin defines a eg:volume parameter, it can be controlled by the host by sending a Set message to the plugin instance:

```
[
    a patch:Set ;
    patch:property eg:volume ;
    patch:value 11.0 ;
]

Similarly, the host could get the current value for this parameter by sending a Get message:

[
    a patch:Get ;
    patch:property eg:volume ;
]
```

The plugin would then respond with the same Set message as above. In this case, the plugin instance is implicitly the subject, but a specific subject can also be given for deeper control.

## Buffers
* **[Buf Size](http://lv2plug.in/ns/ext/buf-size)** - block length and port buffer size info, and block length restriction.
  * [Buffer Size API](https://lv2plug.in/doc/html/group__buf-size.html) / [buf-size.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/buf-size/buf-size.ttl) / [buf-size.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/buf-size/buf-size.meta.ttl)

"This extension defines a facility for plugins to get information about the block length (the sample_count parameter of LV2_Descriptor::run) and port buffer sizes, as well as several features which can be used to restrict the block length. This extension defines features and properties but has no special purpose API of its own. The host provides all the relevant information to the plugin as options."

Properties:
* maxBlockLength
* minBlockLength
* nominalBlockLength
* sequenceSize

Instances:
* boundedBlockLength
* coarseBlockLength
* fixedBlockLength
* powerOf2BlockLength

### Resize
* **[Resize Port](http://lv2plug.in/ns/ext/resize-port)** - `rsz:resize` allows plugins to dynamically resize their output port buffers, + properties describing the space required for a port buffer for static use in data files.
  * [Resize Port API](https://lv2plug.in/doc/html/group__resize-port.html) / [resize-port.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/resize-port/resize-port.ttl) / [resize-port.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/resize-port/resize-port.meta.ttl)

Properties:
* asLargeAs
* minimumSize
	
Instances:
* resize

## Properties
* **[Port Properties](http://lv2plug.in/ns/ext/port-props)** - property vocabulary describing how a plugin can be controlled.
  * [Port Properties API](https://lv2plug.in/doc/html/group__port-props.html) / [port-props.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/port-props/port-props.ttl) / [port-props.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/port-props/port-props.meta.ttl)

This vocabulary defines various properties for plugin ports, which can be used to better describe how a plugin can be controlled. Using this metadata, hosts can build better UIs for plugins, and provide more advanced automatic functionality.

Properties:
* displayPriority
* rangeSteps

Instances:
* causesArtifacts
* continuousCV
* discreteCV
* expensive
* hasStrictBounds
* logarithmic
* notAutomatic
* notOnGUI
* supportsStrictBounds
* trigger

## Parameters
* **[Parameters](http://lv2plug.in/ns/ext/parameters)** - vocabulary of common parameters used to assign meaning to controls.
  * [Parameters API](http://lv2plug.in/ns/ext/parameters/) / [parameters.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/parameters/parameters.ttl) / [parameters.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/parameters/parameters.meta.ttl)

"This vocabulary describes parameters common in audio processing software. A "parameter" is purely a metadata concept, unrelated to any particular code mechanism. Parameters are used to assign meaning to controls (e.g. using lv2:designation for ports) so they can be used more intelligently or presented to the user more efficiently."

Classes:
* ControlGroup
  * CompressorControls
  * EnvelopeControls
  * FilterControls
  * OscillatorControls

Instances:
* amplitude
* attack
* bypass
* cutoffFrequency
* decay
* delay
* dryLevel
* frequency
* gain
* hold
* pulseWidth
* ratio
* release
* resonance
* sampleRate
* sustain
* threshold
* waveform
* wetDryRatio
* wetLevel

### Groups
* **[Port Groups](http://lv2plug.in/ns/ext/port-groups)** - multi-channel groups of LV2 ports.
  * [Port Groups API](https://lv2plug.in/doc/html/group__port-groups.html) / [port-groups.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/port-groups/port-groups.ttl) / [port-groups.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/port-groups/port-groups.meta.ttl)
  * [drobilla.net : GStreamer LV2 Surround](https://drobilla.net/2009/08/12/gstreamer-lv2-surround.html)

Classes:
* Element
* Group
  * AmbisonicGroup
    * AmbisonicBH1P0Group
    * AmbisonicBH1P1Group
    * AmbisonicBH2P0Group
    * AmbisonicBH2P1Group
    * AmbisonicBH2P2Group
    * AmbisonicBH3P0Group
    * AmbisonicBH3P1Group
    * AmbisonicBH3P2Group
    * AmbisonicBH3P3Group
  * DiscreteGroup
    * FivePointOneGroup
    * FivePointZeroGroup
    * FourPointZeroGroup
    * MidSideGroup
    * MonoGroup
    * SevenPointOneGroup
    * SevenPointOneWideGroup
    * SixPointOneGroup
    * StereoGroup
    * ThreePointZeroGroup
  * InputGroup
  * OutputGroup

Properties:
* element
* group
* mainInput
* mainOutput
* sideChainOf
* source
* subGroupOf

Instances:
* center
* centerLeft 
* centerRight
* left
* lowFrequencyEffects
* rearCenter
* rearLeft
* rearRight
* right
* side
* sideLeft
* sideRight

### Morph
* **[Morph](http://lv2plug.in/ns/ext/morph)** - defines port types `morph:MorphPort` and `morph:AutoMorphPort`, the latter of which may automatically change type when the former is changed.
  * [Morph API](https://lv2plug.in/doc/html/group__morph.html) / [morph.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/morph/morph.ttl) / [morph.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/morph/morph.meta.ttl)

"This extension defines two port types: morph:MorphPort, which has a host-configurable type, and morph:AutoMorphPort, which may automatically change type when a MorphPort's type is changed."

Classes:
* AutoMorphPort
* MorphPort

Properties:
* currentType
* supportsType

"nobody cares about Morph and it's not in a state that really belongs in the "recommended standard" list (sorry, flagrant abuse of power on my part there)" --[drobilla](https://drobilla.net/2019/11/13/cleaning-up-the-lv2-extension-mess.html)

### MIDNAM 
* [LV2 + midnam](http://lists.lv2plug.in/pipermail/devel-lv2plug.in/2016-November/001696.html) (Robin Gareus, Nov 2016)
  * [gmsynth.lv2](https://github.com/x42/gmsynth.lv2/blob/master/src/midnam_lv2.h)
  * [drumgizmo](https://drumgizmo.org/wiki/doku.php?id=changelog:drumgizmo-0.9.17#midnam_support_in_lv2)
  * [sfizz](https://github.com/sfztools/sfizz/search?q=midnam&unscoped_q=midnam)
  * a-fluidsynth (of Ardour)
  * [avldrums](https://github.com/x42/avldrums.lv2/blob/master/src/midnam_lv2.h) - hardcoded
* [Carla](https://github.com/falkTX/Carla/search?utf8=%E2%9C%93&q=midnam)

## URID
* **[URID](http://lv2plug.in/ns/ext/urid)** - map URIs to and from integers, usually for performance reasons.
  * [URID API](https://lv2plug.in/doc/html/group__urid.html) / [urid.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/urid/urid.ttl) / [urid.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/urid/urid.meta.ttl)

"This extension defines a simple mechanism for plugins to map URIs to and from integers, usually for performance reasons (e.g. processing events typed by URIs in real time). Typically, plugins map URIs to integers for things they "understand" at instantiation time, and store those values for use in the audio thread without doing any string comparison. This allows for the extensibility of RDF but with the performance of integers."

Instances:
* map
* unmap

* https://gitlab.com/OpenMusicKontrollers/mapper.lv2 - Concurrent lock-free implementation of the LV2 URID extension

## State
* **[State](http://lv2plug.in/ns/ext/state)** - allows hosts to save and restore a plugin instance's state.
  * [State API](https://lv2plug.in/doc/html/group__state.html) / [state.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/state/state.ttl) / [state.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/state/state.meta.ttl)

"The "state" defined here is conceptually a key:value dictionary, with URI keys and values of any type. For performance reasons the key and value type are actually a "URID", a URI mapped to an integer. A single key:value pair is called a "property".

"This state model is simple yet has many benefits:

* Both fast and extensible thanks to URID keys.
* No limitations on possible value types.
* Easy to serialise in almost any format.
* Easy to store in a typical "map" or "dictionary" data structure.
* Elegantly described in Turtle, so state can be described in LV2 data files (including presets).
* Does not impose any file formats, data structures, or file system requirements.
* Suitable for portable persistent state as well as fast in-memory snapshots.
* Keys may be well-defined and used meaningfully across several implementations.
* State may be dynamic, but plugins are not required to have a dynamic dictionary data structure available.

**Do not complicate the state model** - Implementations can assume the following: a) The current port values and state dictionary completely describe a plugin instance, at least well enough that saving and restoring will yield an "identical" instance from the user's perspective. b) Hosts are not expected to save and/or restore any other attributes of a plugin instance.

**The "Property Principle"** - The main benefit of this meaningful state model is that it can double as a plugin control/query mechanism. For plugins that require more advanced control than simple control ports, instead of defining a set of commands, define properties whose values can be set appropriately. This provides both a way to control and save that state "for free", since there is no need to define commands and a set of properties for storing their effects. In particular, this is a good way for UIs to achieve more advanced control of plugins.

This "property principle" is summed up in the phrase: "Don't stop; set playing to false".

Classes:
* Changed
* State

Properties:
* state

Instances:
* interface
* loadDefaultState
* makePath
* mapPath
* threadSafeRestore

## Files
Plugins may need to refer to existing files (e.g. loaded samples) in their state. This is done by storing the file's path as a property just like any other value. However, there are some rules which MUST be followed when storing paths, see state:mapPath for details. Plugins MUST use the type atom:Path for all paths in their state.

Plugins are strongly encouraged to avoid creating files, instead storing all state as properties. However, occasionally the ability to create files is necessary. To make this possible, the host can provide the feature state:makePath which allocates paths for plugin-created files. Plugins MUST NOT create files in any other locations.

* [drobilla.net : Host-generated LV2 file choosers](https://drobilla.net/2013/01/10/host-generated-lv2-file-choosers.html)
* [Using LV2 atom:Path (or how to get files safely in a plugin without a GUI)](http://mountainbikesandtrombones.blogspot.com/2015/06/using-lv2-atompath-or-how-to-get-files.html)

## Options
* **[Options](http://lv2plug.in/ns/ext/options)** - Instantiation time options from hosts to plugins.
  * [Options API](https://lv2plug.in/doc/html/group__options.html) / [options.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/options/options.ttl) / [options.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/options/options.meta.ttl)

"This extension defines a facility for "options", which are dynamic properties that may be changed at run time. There are two facilities for passing options to an instance: opts:options allows passing options at instantiation time, and the opts:interface interface allows options to be dynamically set and retrieved after instantiation. Note that this extension is only for allowing hosts to configure plugins, and is not a "live" control mechanism. For real-time control, use event-based control via an atom:AtomPort with an atom:Sequence buffer.

Classes:
* Option

Properties:
* requiredOption
* supportedOption

Instances:
* interface
* options

## Presets
* **[Presets](http://lv2plug.in/ns/ext/presets)** - vocabulary defining sets of control values and other state. works like a plugin template or overlay. 'banks' function as as sets of presets.
  * [Presets API](https://lv2plug.in/doc/html/group__presets.html) / [presets.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/presets/presets.ttl) / [presets.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/presets/presets.meta.ttl)
  * [preset2lv2](https://gitlab.com/Jofemodo/preset2lv2) - converts a set of native presets and generates an LV2 bundle containing one or more banks.

This vocabulary describes a format for presets (i.e. named sets of control values and possibly other state) for LV2 plugins. The structure of a pset:Preset is deliberately identical to that of an lv2:Plugin, and can be thought of as a plugin template or overlay so existing predicates can be used to describe any data associated with the preset.

Presets may be defined in any bundle, including the plugin's bundle, separate third party preset bundles, or user preset bundles saved by hosts. Since preset data tends to be large, it is recommended that plugins describe presets in a separate file(s) to avoid slowing down hosts. The manifest.ttl of a bundle containing presets should list the presets like so:

```
eg:mypreset
    a             pset:Preset ;
    lv2:appliesTo eg:myplugin ;
    rdfs:seeAlso  <mypreset.ttl> .
```

Classes:
* Bank
* Preset

Properties:
* bank
* preset
* value

Hosts SHOULD save user presets to a bundle in the user-local LV2 directory (for example `~/.lv2`) with a name like <Plugin_Name>_<Preset_Name>.preset.lv2 (for example LV2_Amp_At_Eleven.preset.lv2), where names are transformed to be valid LV2 symbols for maximum compatibility.

It depends on the host how the presets are sorted. Some sort by [uri](https://github.com/falkTX/Carla/blob/develop/source/utils/CarlaLv2Utils.hpp#L2612). It is suggested to use a prefix since starting identifiers with numbers in general is a bad idea, such as "stock" or something, remembering that all the bundled presets aren't necessarily all of the presets as the user can save some, or there can be third-party/host installed ones, etc.

## Units
* **[Units](http://lv2plug.in/ns/extensions/units)** - vocabulary of units for use in processing.
  * [Units API](https://lv2plug.in/doc/html/group__units.html) / [options.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/options/options.ttl) / [options.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/options/options.meta.ttl)
  * [drobilla.net : LV2 Plugin Control Units in Ardour](http://drobilla.net/2014/11/03/lv2-plugin-control-units-in-ardour.html)

This vocabulary defines a number of units for use in audio processing."

## Time
* **[Time](http://lv2plug.in/ns/ext/time)** - property vocabulary for precisely describing a position in time and the passage of time itself, in both real and musical terms.
  * [Time API](https://lv2plug.in/doc/html/group__time.html) / [time.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/time/time.ttl) / [time.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/time/time.meta.ttl)
  * [drobilla.net : LV2 plugin transport synchronisation](https://drobilla.net/2012/11/17/lv2-plugin-transport-synchronisation.html)

"This is a vocabulary for precisely describing a position in time and the passage of time itself, in both real and musical terms. In addition to real time (e.g. seconds), two units of time are used: "frames" and "beats". A frame is a numbered quantum of time. Frame time is related to real-time by the "frame rate" or "sample rate", time:framesPerSecond. A beat is a single pulse of musical time. Beat time is related to real-time by the "tempo", time:beatsPerMinute. Musical time additionally has a "meter" which describes passage of time in terms of musical "bars". A bar is a higher level grouping of beats. The meter describes how many beats are in one bar."

* [OMK timely.lv2](https://gitlab.com/OpenMusicKontrollers/timely.lv2) - utility header for time-based LV2 plugins.

Classes:
* Position
  * Rate
  * Time

Properties:
* bar
* barBeat
* beat
* beatUnit
* beatsPerBar
* beatsPerMinute
* frame
* framesPerSecond
* position
* speed

## Log
* **[Log](http://lv2plug.in/ns/ext/log)** - allows plugins to print log messages with an API much like the standard C printf functions.
  * [Log API](https://lv2plug.in/doc/html/group__log.html) / [log.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/log/log.ttl) / [log.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/log/log.meta.ttl)

"This extension defines a feature, log:log, which allows plugins to print log messages with an API much like the standard C printf functions. This allows, for example, plugin logs to be nicely presented to the user in a graphical user interface."

Classes:
* Entry
  * Error
  * Note
  * Trace
  * Warning

Instances
* log

## UI
* **[UI](http://lv2plug.in/ns/extensions/ui)** - used to create User Interfaces (UIs) for LV2 plugins.
  * [User Interfaces API](https://lv2plug.in/doc/html/group__ui.html) / [ui.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/ui/ui.ttl) / [ui.meta.ttl](https://gitlab.com/lv2/lv2/-/blob/master/lv2/ui/ui.meta.ttl)

"UIs are implemented as an LV2UI_Descriptor loaded via lv2ui_descriptor() in a shared library, and are distributed in bundles just like plugins.

"UIs are associated with plugins in data:

```
@prefix ui: <http://lv2plug.in/ns/extensions/ui#> .

<http://my.plugin>   ui:ui     <http://my.pluginui> .
<http://my.pluginui> a         ui:GtkUI ;
                     ui:binary <myui.so> .
```

where <http://my.plugin> is the URI of the plugin, <http://my.pluginui> is the URI of the plugin UI and <myui.so> is the relative URI to the shared object file.

"It is possible to have multiple UIs for the same plugin, or to have the UI for a plugin in a different bundle from the actual plugin - this way people other than the plugin author can write plugin UIs independently without editing the original plugin bundle.

"Note that the process that loads the shared object file containing the UI code and the process that loads the shared object file containing the actual plugin implementation are not necessarily the same process (and not even necessarily on the same machine). This means that plugin and UI code MUST NOT use singletons and global variables and expect them to refer to the same objects in the UI and the actual plugin. The function callback interface defined in this header is the only method of communication between UIs and plugin instances (extensions may define more, though this is discouraged unless absolutely necessary since the significant benefits of network transparency and serialisability are lost)."

Classes	
* PortNotification
* PortProtocol
* UI
  * CocoaUI
  * Gtk3UI
  * GtkUI
  * Qt4UI
  * Qt5UI
  * WindowsUI
  * X11UI

Properties	
* binary
* notifyType
* plugin
* portIndex
* portNotification
* protocol
* ui
* updateRate
* windowTitle

Instances
* fixedSize
* floatProtocol
* idleInterface
* makeSONameResident
* noUserResize
* parent
* peakProtocol
* portMap
* portSubscribe
* resize
* showInterface
* touch

Further information:
* [harryhaaren: Writing LV2 GUI's: Making it look snazzy](https://harryhaaren.blogspot.com/2012/07/writing-lv2-guis-making-it-look-snazzy.html)
* [LV2 (theoretically) supports multiple UIs per plugin instance.](https://github.com/OpenMusicKontrollers/moony.lv2/issues/3#issuecomment-338474457) - Synthpod
* [Feature request: support for multiple UIs](https://github.com/drobilla/jalv/issues/7) - Jalv
* [Ardour: LV2 options for UI theme](https://github.com/Ardour/ardour/commit/80e30ea0d19815)
* [\[LV2\] RFC: ui:requestParameter feature](http://lists.lv2plug.in/pipermail/devel-lv2plug.in/2020-February/001958.html) - David Robillard, Feb 16

### Avoid GUI frameworks
"I wouldn't say general GUI frameworks are inherently not suitable for plugins, but virtually all of them (in particular Gtk and Qt) aren't because of the [below] problems. (Some of which, in some cases, are sort of surmountable, maybe, but that's sort of beside the point)" --drobilla, #lv2, July 20

"1) meshing with the event loop of the host, 2) global state, 3) dynamic linker conflicts. "general purpose" UI toolkits own the whole application event loop by default and it's extra legwork to make them work with the host having its own already. When you add to the fact that there's no "de facto" cross-toolkit event loop on linux the way there is on windows or macos, you end up with something like suil which has to handle the messy details of specific combinations of plugin/host toolkit interop" --wrl, #lv2, July 20

* [\[LV2\] plea to plugin UI devs](http://lists.lv2plug.in/pipermail/devel-lv2plug.in/2016-March/001593.html) - regarding the major problem when a plugin uses Qt or GTK, Robin Gareus, Mar 16

"**Please avoid big toolkits and be careful with C++**

"gtk2 + gtk3 cannot exist in the same memory-space, likewise Qt4 + Qt5.
This means a gtk2 host cannot load plugins with a gtk3 GUI, nor can
you load a Qt4 plugin at the same time as plugin using a Qt5 GUI.

"While gtk and Qt allows for nicely portable applications, that is
definitely not true for plugin GUIs. fltk is not trivial either.
There are all sorts of edge-cases: e.g. relocating the library
(dependent paths, modules), static initialization/unloading and ABI
compatibility...

"The latter also extends to dependencies direct or indirect. A recent
example is sigc++ gcc4/gcc5 ABI incompatibility (gtkmm uses sigc++)."

### Libraries
Related to plugins:
* [Suil](https://drobilla.net/software/suil) - lightweight library for loading and wrapping LV2 plugin UIs.
* [Pugl](https://drobilla.net/software/pugl) - a minimal portable API for OpenGL GUIs. [API](https://lv2.gitlab.io/pugl)
  * [lvtk/go-pugl](https://github.com/lvtk/go-pugl) - Go bindings for Pugl
  * [osch/lua-lpugl](https://github.com/osch/lua-lpugl) - a minimal Lua-API for building GUIs
  * [johannes-mueller/pugl-sys](https://github.com/johannes-mueller/pugl-sys) - a rust wrapper for Pugl
  * [johannes-mueller/pugl-ui](https://github.com/johannes-mueller/pugl-ui) - Rust stub crate for GUI-toolkits using pugl
  * [johannes-mueller/jilar](https://github.com/johannes-mueller/jilar) - Johannes' pugl-ui widget set for LV2 plugins
* https://github.com/brummer10/Xputty - A damn tiny abstraction Layer to create X11 window/widgets with cairo surfaces.
  * [Xgain_x11ui.c](https://github.com/brummer10/Xputty/blob/master/Xgain.lv2/gui/Xgain_x11ui.c)
  * https://github.com/brummer10/knobmake - create horizontal knob frames with cairo
* [sinsynth_gui.cpp](https://github.com/harryhaaren/lv2/blob/dce275045d609625f4ffa5f4ae5e4c9f55093edf/plugins/eg-sinsynth.lv2/sinsynth_gui.cpp)
* [OpenAV AVTK](http://openavproductions.com/avtk/)
  * [AVTK - the UI Toolkit behind OpenAV Software](http://lac.linuxaudio.org/2015/papers/16.pdf) - PDF by Harry Van Haaren
* https://gitlab.com/OpenMusicKontrollers/d2tk - performant, dyamic, immediate-mode GUI tool kit in C which partially renders on-change only by massively hashing-and-cashing of vector drawing instructions and on-demand rendered sprites.
  * https://gitlab.com/OpenMusicKontrollers/d2tk.lv2 - Example LV2 plugin bundle for d2tk based GUIs
* https://github.com/x42/robtk - Robin's LV2 UI ToolKit. x42. Robin doesn't recommend using.
  * https://github.com/domohawk/rtkgain - example LV2 plugin for robtk
  * [LV2 JACK wrapper](https://github.com/x42/robtk/blob/master/jackwrap.c#L638-L671)
* https://github.com/alex-tee/ztoolkit - (Ztk) is a GUI toolkit for LV2 plugins heavily inspired by GTK, used by Zrythm
* [MRuby-Zest](https://github.com/mruby-zest) - used by ZynAddSubFX
  * [LAC 2018: MRuby-Zest: a Scriptable Audio GUI Framework](https://media.ccc.de/v/lac2018-38-mruby_zest_a_scriptable_audio_gui_framework) - video of talk by Mark McCurry.
* https://github.com/sjaehn/BWidgets - Widget toolkit based on Cairo and PUGL, used by BSEQuencer, etc.
  * https://github.com/sjaehn/BAmp - Simple amplifier LV2 plugin using BWidgets GUI.
* https://github.com/geontime/redkite - small GUI toolkit, used by Geonkick
* [OMK widgets.lv2](https://gitlab.com/OpenMusicKontrollers/widgets.lv2) - LV2 widgets plugins
* https://github.com/original-male/ntk - fork of FLTK 1.3.0, adds graphics rendering via Cairo, transparent/overlapping widgets, internals streamlining, further and improved widgets, used by Non-DAW

Other projects:
* https://github.com/Immediate-Mode-UI/Nuklear - a minimal-state, immediate-mode graphical user interface toolkit written in ANSI C and licensed under public domain.
  * https://git.open-music-kontrollers.ch/lv2/nuk.lv2/about - Example LV2 plugin bundle for the nuklear GUI
* [oui-blendish](https://bitbucket.org/duangle/oui-blendish/src/default/) - layouting and handling input + NanoVG drawing functions imitating the Blender 2.5 UI look.
* https://github.com/memononen/nanovg - Antialiased 2D vector drawing library on top of OpenGL for UI and visualizations.
  * https://github.com/jpcima/skeleton.lv2 - Quick-start template for LV2 plugins with GUI
	* https://github.com/ocornut/imgui - bloat-free graphical user interface library for C++.
* https://github.com/wrl/rutabaga - a toolkit for developing user interfaces with openGL.
* [Yue](https://libyue.com/) - library for creating native cross-platform GUI apps.
* [LittlevGL](https://littlevgl.com/) - embedded GUI Library.
* [nana](https://github.com/cnjinhao/nana) - cross-platform GUI applications with modern C++11 style.
* https://github.com/andlabs/libui - Simple and portable (but not inflexible) GUI library in C.
* [GLV GUI Toolkit](http://w2.mat.ucsb.edu/glv/) - a GUI building toolkit written in C++ for Linux, OSX, and Win32.
* [SDL-widgets](http://members.chello.nl/w.boeke/SDL-widgets/) - a GUI toolkit on top of the SDL libraries, written in C++.
* https://github.com/lvtk/cefui - [CEF3](https://bitbucket.org/chromiumembedded/cef/wiki/GeneralUsage) powered LV2 UI
* https://github.com/moddevices/modgui-embed - allows regular hosts to see MODGUIs as if they were LV2 X11 UIs.

### File dialogs
* https://github.com/x42/sofd - Simple Open File Dialog for X11 without toolkit
* https://github.com/samhocevar/portable-file-dialogs - Portable GUI dialogs library, C++11, single-header
* https://github.com/brummer10/XFileSelect - A simple file select dialog.

### Drag & drop
* https://github.com/lv2/suil/pull/12

### Inline display
Support for displaying a miniaturized generic view directly in the host's GUI. Requires the use of Instance Access.

* [Ardour inlinedisplay](https://github.com/Ardour/ardour/search?q=inlinedisplay&unscoped_q=inlinedisplay)
* [Carla inlinedisplay](https://github.com/falkTX/Carla/search?q=inlinedisplay&unscoped_q=inlinedisplay)
* [Synthpod inlinedisplay](https://gitlab.com/search?utf8=%E2%9C%93&search=inlinedisplay&group_id=&project_id=2772199&search_code=true&repository_ref=master&nav_source=navbar)
* [x42/robtk](https://github.com/x42/robtk/blob/master/lv2_rgext.h#L23)
* [LSP Plugins inlinedisplay](https://github.com/sadko4u/lsp-plugins/search?q=inlinedisplay&unscoped_q=inlinedisplay)

### KXStudio UI
* [KXStudio External UI](https://kx.studio/ns/lv2ext/external-ui) - subclass of http://lv2plug.in/ns/extensions/ui/#UI just like http://lv2plug.in/ns/extensions/ui/#GtkUI is. It defines LV2UI_Widget pointer/handle as a pointer to LV2_External_UI_Widget
  * https://github.com/KXStudio/LV2-Extensions/tree/master/kx-external-ui.lv2

In MOD Devices, every plugin has a real pedal like representation in a web based environment, with several plugins in a pedalboard. For this, each plugin must have its html code that allows the browser to properly render it. 

* [mod-sdk](https://github.com/moddevices/mod-sdk) - SDK to implement the MOD gui interface
  * [MOD SDK - MOD Wiki](https://wiki.moddevices.com/wiki/MOD_SDK)

The SDK's goal is to allow LV2 plugin developers to implement the MOD Graphical User Interface extension using a template wizard to easily create a plugin GUI without the need to write any line of code, test the plugins and deploy them into a MOD device.

* https://wiki.moddevices.com/wiki/Preparing_the_Bundle - In this page you will learn how to add the features of the MODGUI extension to an existing LV2 plugin bundle. This is a very mechanical procedure and all you need to know is how to edit some text files in a plain text editor, such as notepad. No programming skills are needed.

### Testing
* https://github.com/ventosus/alluis.lv2 - LV2 plugin to test various LV2 UI toolkits.
* https://github.com/ventosus/customui.lv2 - LV2 plugin to test custom LV2 UI.
* https://github.com/x42/debug.lv2 - Test/Debug plugin (X11, linux only)
* https://github.com/drobilla/glamp.lv2 - LV2 plugin for testing GLFW UIs.
* https://git.cuprictea.org/vkpugltest - Vulkan

## Processing
### Worker
* **[LV2 Worker](http://lv2plug.in/ns/ext/worker/)** - allows scheduling of work to be performed in another thread.
  * [Worker API](https://lv2plug.in/doc/html/group__worker.html)

"This extension allows plugins to schedule work that must be performed in another thread. Plugins can use this interface to safely perform work that is not real-time safe, and receive the result in the run context. The details of threading are managed by the host, allowing plugins to be simple and portable while using resources more efficiently."

### Thread
* [Prototype thread extension by x42 · Pull Request #33 · lv2/lv2](https://github.com/lv2/lv2/pull/33) - inform plugins to set-up correct realtime schedule priorities for required background threads.

### Instance / Data Access
* [LV2 Instance Access](http://lv2plug.in/ns/ext/instance-access)
  * [LV2: Instance Access](https://lv2plug.in/doc/html/group__instance-access.html)

"This extension defines a feature which allows plugin UIs to get a direct handle to an LV2 plugin instance (LV2_Handle), if possible. Note that the use of this extension by UIs violates the important principle of UI/plugin separation, and is potentially a source of many problems. Accordingly, use of this extension is highly discouraged, and plugins should not expect hosts to support it, since it is often impossible to do so."

* [LV2 Data Access](http://lv2plug.in/ns/ext/data-access)
  * [LV2: Data Access](https://lv2plug.in/doc/html/group__data-access.html)

"This extension defines a feature, LV2_Extension_Data_Feature, which provides access to LV2_Descriptor::extension_data() for plugin UIs or other potentially remote users of a plugin. Note that the use of this extension by UIs violates the important principle of UI/plugin separation, and is potentially a source of many problems. Accordingly, use of this extension is highly discouraged, and plugins should not expect hosts to support it, since it is often impossible to do so."

"the Data Access and Instance Access extensions are really just parts of the same thing and should live together" --drobilla

## Dynamic Manifest
* **[Dynamic Manifest](http://lv2plug.in/ns/ext/dynmanifest)** - write plugin libraries where data is dynamically generated at runtime (e.g. API wrappers).
  * [Dynamic Manifest API](https://lv2plug.in/doc/html/group__dynmanifest.html)
  * [NASPRO](http://naspro.sourceforge.net/plugins.html#naspro-bridges) - allow you to use plugins developed for other plugin standards in LV2 hosts.

"The LV2 API, on its own, cannot be used to write plugin libraries where data is dynamically generated at runtime (e.g. API wrappers), since LV2 requires needed information to be provided in one or more static data (RDF) files. This API addresses this limitation by extending the LV2 API."

"it's a pretty ugly solution, and the caveats of using it currently aren't very clear." --drobilla

## Further extensions
### MOD
* **[MOD](http://moddevices.com/ns/mod)** - properties for describing MOD Devices related data.

"This is a vocabulary for describing extra plugin data specific to MOD software and devices."

Classes:
* ControlVoltagePlugin
* DelayPlugin
* DistortionPlugin
* DynamicsPlugin
* FilterPlugin
* GeneratorPlugin
* MIDIPlugin
* MaxGenPlugin
* ModulatorPlugin
* ReverbPlugin
* SimulatorPlugin
* SpatialPlugin
* SpectralPlugin
* UtilityPlugin

Properties:
* brand
* builderVersion
* default
* label
* maximum
* minimum
* rangeSteps
* releaseNumber

Instances	
* notStompboxCapable
* tapTempo
* tempoRelatedDynamicScalePoints

Files:
* mod.doap.ttl
* mod.ttl

### KXStudio
See also **KXStudio UI**

* [KXStudio LV2 Namespace](https://kx.studio/ns/lv2ext) - [lv2_kxstudio_properties.h](https://github.com/DISTRHO/DPF/blob/master/distrho/src/lv2/lv2_kxstudio_properties.h)
  * https://github.com/KXStudio/LV2-Extensions/tree/master/kx-meta
* [KXStudio Programs](https://kx.studio/ns/lv2ext/programs) - allows a host to access plugin-side midi-mapped programs (ala DSSI style, but for LV2). It is not the same as LV2 Presets, which defines host-side presets where the plugin has no control or role whatsoever.
  * https://github.com/KXStudio/LV2-Extensions/tree/master/kx-programs.lv2
* [KXStudio Realtime-Safe Memory Pool](https://kx.studio/ns/lv2ext/rtmempool) -  LV2 realtime safe memory pool extension definition.
  * https://github.com/KXStudio/LV2-Extensions/tree/master/kx-rtmempool.lv2

### OMK
* [OMK espressivo.lv2](https://gitlab.com/OpenMusicKontrollers/espressivo.lv2) - LV2 plugin bundle to handle expressive events.
* [OMK canvas.lv2](https://git.open-music-kontrollers.ch/lv2/canvas.lv2/about/) - LV2 canvas extension.

# Libraries
## C
* [lv2kit](https://github.com/lv2/lv2kit) - Meta-repository for building all LV2 libraries at once
* [Sord](https://drobilla.net/software/sord) - lightweight C library for storing RDF data in memory.
  * [Sord API](http://drobilla.net/docs/sord)
* [Serd](https://drobilla.net/software/serd) - lightweight C library for RDF syntax which supports reading and writing Turtle, TRiG, NTriples, and NQuads.
* [props.lv2](https://gitlab.com/OpenMusicKontrollers/props.lv2) - utility header for property based LV2 plugins.

## C++
* [LVTK](https://lvtk.org/) - an API for writing LV2 Plugins in C++.
* https://github.com/MartinPreinfalk/lv2cpp - C++ LV2 audio plugin development library.
* https://github.com/milasudril/lv2plug - Lightweight LV2 interface wrapper
* [plugingizmo](http://cgit.drumgizmo.org/plugingizmo.git/) - plugin wrapper classes used by DrumGizmo.

## Rust
* https://github.com/RustAudio/rust-lv2 - A safe, fast, and ergonomic Rust library to create LV2 plugins for audio processing or synthesis, on any platform.
* https://github.com/bepzi/lv2-sys - Unsafe Rust bindings to the LV2 audio plugin standard.
* https://github.com/poidl/lv2 - Minimal LV2 interface for Rust
* https://github.com/rtbo/lv2-rs - LV2 audio plugins in safe Rust
  * [Prokopyl comments on lv2rs: Creating LV2 plugins in Rust](https://old.reddit.com/r/rust/comments/bawmbs/lv2rs_creating_lv2_plugins_in_rust/ekf32o7/)
  * [LV2 crate implementation and design - Ecosystem / lv2 - Rust Audio](https://rust-audio.discourse.group/t/lv2-crate-implementation-and-design/71)
  * https://crates.io/crates/lv2rs
* https://github.com/poidl/lv2_raw - Exposes the raw LV2 interface to Rust
* https://github.com/allen-marshall/lv2-se-bundle - Rust library for reading/writing LV2 bundle RDF data.

## Go
* https://github.com/lvtk/go - LV2 related Go bindings and packages.
* https://github.com/lvtk/go-lv2 - Go bindings for LV2.

## ECL Common Lisp
* https://github.com/psilord/lv2-ecl - LV2 plugins in Embeddable Common-Lisp

## Pure
* https://github.com/agraef/pure-lang/tree/master/pure-lv2 - generic LV2 plugin wrapper for Pure.
  * [pure-lv2 — Pure Language and Library Documentation](https://agraef.github.io/pure-docs/pure-lv2.html#)

# Frameworks
* [DPF](https://github.com/DISTRHO/DPF) - DISTRHO Plugin Framework. Allows developers to create plugins with custom UIs using a simple C++ API. DPF can build for LADSPA, DSSI, LV2 and VST formats.
  * [Let's make some plugins!](https://media.ccc.de/v/minilac16-ltsmakesomeplugins) - video of LAC 2016 talk by falkTX.
  * https://github.com/DISTRHO/DPF/tree/master/examples
  * https://github.com/DISTRHO/gl-examples - examples and test code for the DPF UI toolkit.
  * https://github.com/DISTRHO/DPF-Plugins/tree/master/plugins
  * https://github.com/DISTRHO/DISTRHO-Ports/tree/master/ports
  * https://github.com/DISTRHO/DISTRHO-Ports-Extra/tree/master/ports
  * https://github.com/SpotlightKid/cookiecutter-dpf-effect - cookiecutter project template for DPF.
    * https://github.com/osamc-lv2-workshop/lv2-workshop/blob/master/my-first-lv2-plugin.rst
  * https://github.com/SpotlightKid/cookiecutter-dpf-faust - cookiecutter project template for DPF using FAUST.
* JUCE - has [no official LV2 support](https://github.com/WeAreROLI/JUCE/issues/123)
  * [DPF JUCE fork](https://github.com/DISTRHO/juce/tree/juce6) - DISTRHO Plugin Framework version, separated to into two .cpp Wrapper and Wrapper_Exporter files
  * [lv2-porting-project/JUCE](https://github.com/lv2-porting-project/JUCE) - with system-wide LV2 path includes, [patch](https://linuxmusicians.com/viewtopic.php?p=112936#p112936) against deadlock, using the previous "single file" version 
    * https://github.com/lvtk/jlv2 - A JUCE module which provides a LV2PluginFormat, pre alpha.
* [mod-plugin-builder](https://github.com/moddevices/mod-plugin-builder) - toolchain and libraries used in MOD Devices.
* [Dplug](https://github.com/AuburnSounds/Dplug/issues/307) - Make audio plug-ins with D (support VST2 / VST3 / AU / AAX / LV2, macOS/Windows/Linux).
  * https://github.com/AuburnSounds/Dplug/wiki/Dplug-LV2-Guide
* https://github.com/danilobellini/audiolazy - Expressive Digital Signal Processing (DSP) package for Python
  * https://github.com/danilobellini/lz2lv2 - LV2 plugin code generator from AudioLazy/Python code.
  * https://github.com/danilobellini/lz-plugins-lv2
* https://bitbucket.org/agraef/faust-lv2 - LV2 plugin architecture for the FAUST programming language.
  * [LAC 2016: Plugin Programming with FAUST](https://media.ccc.de/v/minilac16-pluginprgammingfaust)
* https://git.open-music-kontrollers.ch/lv2/mephisto.lv2 - a Just-in-Time FAUST compiler embedded in an LV2 plugin.
* https://github.com/x37v/pdlv2 - turns Pure Data patches into LV2 plugins.
* https://github.com/pierreguillot/Camomile - a plugin with Pure Data embedded that offers to load and to control patches inside a digital audio workstation.
* https://github.com/hotguac/Sprola - a DSL with the purpose of simplifying the creation of an audio plugin in the LV2 format. Other plugin targets and GUI creation is out of the project's scope.
* https://github.com/bgribble/mfp - Music For Programmers, a graphical patching language, patches can be saved as LV2 plugins
* https://github.com/bipscript/bipscript - a scripting language for creating music with [LV2](http://www.bipscript.org/en/api/Lv2/index.html) features
* [dkbuilder](https://linuxmusicians.com/viewtopic.php?p=102568) - from circuit to LV2 plugin / [simulate a Poweramp](https://linuxmusicians.com/viewtopic.php?f=44&t=19806).
* [iPlug2](https://github.com/iPlug2/iPlug2/issues/105) (ALPHA)

# Utilities
* [lv2ls](http://drobilla.net/man/lv2ls.1.html) - list all LV2 plugins installed locally.
  * To output plugin uri and name together; `IFS=$'\n' arr=($(lv2ls)) && IFS=$'\n' arr2=($(lv2ls -n)) && for (( i=0; i<${#arr[*]}; ++i)); do printf "%s %s\n" "${arr[$i]}" "${arr2[$i]}"; done`
* [lv2info](http://drobilla.net/man/lv2info.1.html) - print information about an installed LV2 plugin.
* [lv_plugin_uris.py](https://github.com/SpotlightKid/jack-audio-tools/blob/master/lv2/lv2_plugin_uris.py) - print URIs associated with an LV2 plugin

## Presets
* [lv2_list_plugin_presets.py](https://github.com/SpotlightKid/jack-audio-tools/blob/master/lv2/lv2_list_plugin_presets.py) - list all preset URIs of an LV2 plugin with the given URI
* https://gitlab.com/Jofemodo/preset2lv2 - converts several native preset formats to an LV2 bundle containing one or more banks
* [carxp2lv2presets.py](https://github.com/SpotlightKid/jack-audio-tools/blob/master/carla/carxp2lv2presets.py) - Export plugin settings from a Carla project file (.carxp) as LV2 preset bundles

## Development
* https://github.com/DISTRHO/PawPaw - a Cross-Platform build scripts setup for static libraries and audio plugins
* https://github.com/lvtk/ttl2c - Turtle  to header conversion utility for LV2 Plugin developers.
* [lv2-ttl-generator](https://github.com/lv2-porting-project/lv2-ttl-generator) - small tool creates the needed .ttl files out of the plug-in binaries (.so) for the .lv2 bundle
  * [Automatically generate lv2 ttl data · zynaddsubfx](https://github.com/zynaddsubfx/zynaddsubfx/commit/080bd3d3fed67f30df12a8ea164e12abeb9d2c40)
* [manifest_gen.scm](https://github.com/zrythm/ZPlugins/blob/master/plugins/manifest_gen.scm) - returns the manifest.ttl for a plugin, written in LISP.
* https://github.com/x42/lv2toweb - create XHTML documentation for LV2 plugins.
* https://github.com/nettings/lv2rdf2html - automatic generation of generic HTML/jQuery web GUIs for LV2 plugins based on RDF metadata.
* https://github.com/moddevices/python-rdfmodel - library to extract structured data from LV2 TTL files
* https://github.com/steveb/firce - Genenerates LV2 Impulse Response plugins from audio files

## Testing
* [sord_validate](http://drobilla.net/man/sord_validate.1.html) - Validate RDF data, checks that all used properties are actually defined, and that the domain and range of properties is explicitly correct. Given an appropriate schema, this is enough to validate against most of the standard XSD datatypes.
  * [Validating LV2 Data](http://lv2plug.in/pages/validating-lv2-data.html)
  * [lv2_validate](https://gitlab.com/lv2/lv2/blob/master/util/lv2_validate.in) - Validate the given ttl files against the installed LV2 spec using sord_validate.
* [lv2lint](https://git.open-music-kontrollers.ch/lv2/lv2lint/about) - check whether a given LV2 plugin is up to the specification. `for uri in $(lv2ls | grep example.org/lv2/plugin); do lv2lint $uri; done`
* [lv2-plugin-checker](https://github.com/jpcima/lv2-plugin-checker) - outputs basic plugin information.
* [Torture tester](http://carlh.net/plugins/torture.php) - a program to help with testing of LADSPA and LV2 plugins.
* [falkTX/lv2-state-test](https://github.com/falkTX/lv2-state-test) - A simple and dumb lv2 plugin to test host state support.

### Benchmarking
* [lv2bench](https://drobilla.net/2012/08/22/benchmarking-lv2-plugins.html)
  * [drobilla.net : Benchmarking LV2 plugins](https://drobilla.net/2012/08/22/benchmarking-lv2-plugins.html)
* [lv2bm](https://github.com/moddevices/lv2bm) - a benchmark tool for LV2 plugins, inspired in the lv2bench of lilv utils and the Torture tester.

### Audio
* [LiamLombard/level-tester.lv2](https://github.com/LiamLombard/level-tester.lv2) - Simple LV2 audio plugin which logs input levels.
* [x42/nodelay.lv2](https://github.com/x42/nodelay.lv2) - audio delay line with latency reporting.

### MIDI
* [x42/mididebug.lv2](https://github.com/x42/mididebug.lv2) - MIDI message generator.
* [jpcima/midifuzz](https://github.com/jpcima/midifuzz) - MIDI Fuzzer to test plugin robustness

# LV2 hosts
## Libraries
### C
* [Lilv](http://drobilla.net/software/lilv) - host library.
  * [Lilv API Reference](https://drobilla.net/docs/lilv/) - a simple yet powerful C API for using LV2 plugins.
  * [Lilv Python Reference](http://drobilla.net/docs/lilv/python/) - Python interface.
  * https://github.com/moddevices/lilvlib - build script for lilvlib and its python3-lilv dependency.

### C+
* https://github.com/adsr/lv2h
* https://github.com/harryhaaren/Lv2Host - simple class that will load a LV2 plugin.

### C#
* https://github.com/atsushieno/lilv-sharp - lilv C# binding (very immature) you cannot really generate the sources without fixed lilv.

### Rust
* https://github.com/pombredanne/rust-lilv - Rust bindings for lilv, a library for simple use of LV2 plugins
* https://github.com/wmedrano/lilv-sys-rs - FFI for lilv, a C library to make the use of LV2 plugins simple.

### OCaml
* https://github.com/savonet/ocaml-lilv - OCaml bindings to the lilv library for using LV2 plugins.

### Pure
* https://github.com/agraef/pure-lang/tree/master/pure-lilv - provides a Pure module for Lilv.

## Standalone hosts
* [Jalv](https://github.com/drobilla/jalv) - real-time JACK host which supports MIDI, embedded GUIs, presets, state saving, and other features. There are several Jalv executables: jalv, jalv.gtk, jalv.gtk3, jalv.gtkmm, jalv.qt4, and jalv.qt5.
  * [jalv_select](https://github.com/brummer10/jalv_select) - little app to select LV2 plugins for run with jalv.
* [mod-host](https://github.com/moddevices/mod-host) - LV2 host for Jack controllable via socket or command line.
* carla-single - single plugin of Carla
* [x42/jackwrapper.c](https://github.com/x42/robtk/blob/master/jackwrap.c) - a minimal LV2 host.
* https://github.com/giuliomoro/lv2host - an LV2 host with Bela example.
* https://github.com/burillo-se/lv2host-go - A simple LV2Host written in C++ with bindings in C and Go.
  * https://github.com/burillo-se/lv2hostconfig - Config parser for LV2 host

## Audio processing tools
* [lv2apply](http://drobilla.net/man/lv2apply.1.html) - apply an LV2 plugin to an audio file.
* [LV2proc](http://naspro.sourceforge.net/applications.html) - a simple command line effect processor using LV2 plugins.
* [lv2file](https://github.com/jeremysalwen/lv2file) - a simple program which you can use to apply effects to your audio files.
* [Audacity](https://sourceforge.net/projects/audacity) - a free, easy-to-use, multi-track audio editor and recorder for Windows, Mac OS X, GNU/Linux and other operating systems.
  * https://wiki.audacityteam.org/wiki/LV2_Categories
* [ecasound](https://ecasound.seul.org/ecasound/Documentation/examples.html#lv2) - a software package designed for multitrack audio processing.
* [GStreamer](https://gstreamer.freedesktop.org/) - multimedia framework
  * https://github.com/wwmm/pulseeffects

## Graph & rack routing
* [Ingen](http://drobilla.net/software/ingen) - a modular graph based audio processing system for JACK and LV2 based systems.
  * [LAC 2015: "Ingen: A Meta-Modular Plugin Environment"](http://lac.linuxaudio.org/2015/video.php?id=21&h=576) - video of talk by David Robillard
  * [Ingen: A Meta-Modular Plugin Environment](https://lac.linuxaudio.org/2015/papers/24.pdf) - PDF by David E. Robillard.
  * [drobilla.net : Ingen as LV2 in Ardour](https://drobilla.net/2013/06/08/ingen-as-lv2-in-ardour.html)
* [Carla](https://kx.studio/Applications:Carla) - fully-featured audio plugin host, both a stand-alone programme and an LV2 plugin, graph and rack modes, support for many audio drivers, plugin and soundfont formats, as well as sessions, MIDI and OSC control.
  * [LAC 2018: Carla Plugin Host Feature overview and workflows](https://media.ccc.de/v/lac2018-24-carla_plugin_host_feature_overview_and_workflows) - video of talk by Filipe Coelho.
* [Synthpod](https://open-music-kontrollers.ch/lv2/synthpod) - fills the gap between textual (e.g. SuperCollider) and visual flow (e.g. Pure Data) paradigms, for live performances or general audio and event filtering, runs stand-alone or as a plugin, allows non-linear patching where only strictly linear connections are supported (e.g. as in most DAWs).
  * [Using Synthpod to build a Morse Code Practice Oscillator](https://youtu.be/T32_0cEBKts?t=53) - short demo.
* [mod-ui](https://github.com/moddevices/mod-ui) - Web-based interface for the MOD
  * [mod-app](https://github.com/moddevices/mod-app) - MOD desktop application
* [Element](https://kushview.net/element/) - modular plugin host with graph and mixer.
  * [Element turorials](https://www.youtube.com/playlist?list=PLc_ONeemluXuMohWTQ1YLYkTj2PVn8G_S) - video playlist.
* [Guitarix](http://guitarix.org/) - a virtual guitar amplifier for Linux running on Jack Audio Connection Kit. It is free as in speech and free as in beer.
  * [\[Guitarix\] - Built in Cabs vs IR's](https://www.youtube.com/watch?v=XSWTTg-m44s) - short overview video.
* [Calvo](https://github.com/ajboni/calvo) - TUI rack host using Jalv+Node.js
* [pd-lv2plugin](https://bitbucket.org/agraef/pd-lv2plugin) - an LV2 plugin host for Pure Data.

## DAW / 'groovebox'
* [Ardour](https://ardour.org/) - DAW. Record, Edit, and Mix on Linux, macOS and Windows.
* [Qtractor](https://qtractor.sourceforge.io/qtractor-index.html#Intro) - an Audio/MIDI multi-track sequencer application written in C++ with the Qt framework.
* [MusE](http://muse-sequencer.org) - a MIDI/Audio sequencer with recording and editing capabilities.
* [Zrythm](https://www.zrythm.org) - a highly automated and intuitive digital audio workstation 
* [Traverso-DAW](https://traverso-daw.org) - a digital audio workstation designed to be an extension of your creativity and workflow.
* [Harrison-Mixbus](https://harrisonconsoles.com/site/mixbus.html) - a full-featured digital audio workstation for recording, editing, mixing, and mastering your music.
* [Advanced Gtk+ Sequencer](http://www.nongnu.org/gsequencer/) - play, capture and create music, with MIDI, piano roll, automation and wave form editor, sampler, soundfonts and virtual instruments.
* Any DAW that supports VST2 by using Carla as a plugin.
* Any DAW that supports VST2 by using [x42/lv2vst](https://github.com/x42/lv2vst).
* Any DAW that supports VST2/VST3/AU/AAX by using Element as a plugin.

## DJing
* [Mixxx](https://mixxx.org/) - [lv2_support](https://www.mixxx.org/wiki/doku.php/lv2_support)

## Audio & video processing
* [ffmpeg](https://ffmpeg.org/ffmpeg-filters.html#lv2)
* [vlc-lv2](https://github.com/x42/vlc-lv2) - LV2 Audio Plugin Host for VLC.
* [Cinelerra GG Infinity](https://www.cinelerra-gg.org)
* [Liquidsoap](https://github.com/savonet/liquidsoap/issues/245) - a swiss-army knife for multimedia streaming.

## Windows
Windows hosts include Ardour, Mixbus, Carla and Ingen (no-precompiled binary). Possibly Audacity.

## Android
* https://github.com/atsushieno/cerbero/tree/aap - "has some hidden gems, namely the following forks;"
  * https://github.com/atsushieno/lilv/tree/android
  * https://github.com/atsushieno/serd/tree/android
  * https://github.com/atsushieno/sord/tree/android

## Hardware
* [MOD Devices](https://wiki.moddevices.com/wiki/Main_Page) - MOD Duo / MOD Duo X.
  * [Mod Duo X: A Portable Open-Source Powerhouse](https://www.youtube.com/watch?v=CFWWy3d5tww) - video by Benn Jordan (The Flashbulb)
  * [Pedalboards - MOD Devices](https://pedalboards.moddevices.com)
  * [LAC 2016: Publishing your LV2 plugins to the MOD Cloud](https://media.ccc.de/v/minilac16-publishingyourlv2)
  * [MOD-DOCKER](https://github.com/ajboni/mod-docker) - a MOD DUO emulator using Docker.
  * [MODEP](https://blokas.io/modep/) - a MOD DUO emulator for Raspberry Pi.
  * [LAC 2018: MOD: building a sustainable Linux Audio based business](https://media.ccc.de/v/lac2018-102-mod_building_a_sustainable_linux_audio_based_business#t=25)
* [Poly Effects](https://www.polyeffects.com/) - Poly Digit / Poly Beebo
  * [Poly Digit and Beebo Pedals: Modular Multi-touch Mania](https://www.youtube.com/watch?v=Tyj9WVbXj8g) - video by Benn Jordan (The Flashbulb)
* [Zynthian](http://zynthian.org) ([GitHub](https://github.com/zynthian/zynthian-sys)) - open synth platform.
* [Pedal Pi](https://github.com/PedalPi) - DIY programmable guitar pedal using a Raspberry Pi Zero.
  * [PluginsManager documentation](https://pedalpi-pluginsmanager.readthedocs.io)
* [pitracker](https://www.joebutton.co.uk/blog/baremetal-midi-lv2-raspberrypi) - baremetal MIDI player/LV2 synth host for the Raspberry Pi.

# LV2 plugins
These lists are not exhaustive.

## Collections and listings
* [DISTRHO Ports](https://distrho.sourceforge.io/ports.php) - cross-platform audio plugins.
* [x42-plugins](http://x42-plugins.com/x42/) - professional audio processing units.
* [sadko4u/lsp-plugins](https://github.com/sadko4u/lsp-plugins) - tuned audio dsp plugins.
* [GxPlugins.lv2](https://github.com/brummer10/GxPlugins.lv2) - a set of extra plugins from the Guitarix project.
* [mod-utilities](https://github.com/moddevices/mod-utilities) - MOD utility LV2 plugins.
* [zamaudio/zam-plugins](https://github.com/zamaudio/zam-plugins)
* [swh-lv2](https://github.com/swh/lv2/tree/master/plugins) - port of the SWH plugins.
* [ssj71/infamousPlugins](https://github.com/ssj71/infamousPlugins)
* [Teliasopia Plugins](https://sourceforge.net/projects/teliasopia/)
* [ArtyFX](http://openavproductions.com/artyfx/) - artistic real-time audio effects from OpenAV.
* [ycollet/psi-plugins](https://github.com/ycollet/psi-plugins) - psi-plugins from bsjones, uses the ntk widget library.
* [ssj71/rkrlv2](https://github.com/ssj71/rkrlv2) - Rakarrack effects ported to LV2.
* [MDA-LV2](http://drobilla.net/software/mda-lv2) - port of the MDA plugins by Paul Kellett.
* [caps-lv2](https://github.com/moddevices/caps-lv2) - port for the CAPS Audio Plugin Suite.
* [moddevices/tap-lv2](https://github.com/moddevices/tap-lv2) - port of the TAP (Tom's Audio Processing) plugins.
* [linuxmao-org/njl-lv2](https://github.com/linuxmao-org/njl-lv2) - port of Nick Lambs njl plugins.
* [linuxmao-org/shiru-plugins](https://github.com/linuxmao-org/shiru-plugins) - port of Shiru's plugins, using DPF.
* https://github.com/remaincalm/dpfports - remaincalm effects suite ported to DPF environment.
* [DISTRHO ndc Plugs](https://github.com/DISTRHO/ndc-Plugs) - DPF'ied ports of some plugins from Niall Moody.
* https://github.com/klem23/noise_factory - plugins for digital music on Linux.
* [Calf Studio Gear](http://calf-studio-gear.org/)
* https://wiki.linuxaudio.org/apps/all/lv2
* https://wiki.thingsandstuff.org/Effects etc.

Precompiled LV2 plugins for Windows and macOS are available from DISTRHO, Zam, x42, Open Music Kontrollers, and come bundled with Carla, Ardour, as well as the non-free XT plugins with Harrison Mixbus.

## Tools
* [OpenMusicKontrollers/sherlock.lv2](https://gitlab.com/OpenMusicKontrollers/sherlock.lv2) - visualizing LV2 atom, MIDI and OSC events.
* [OpenMusicKontrollers/tracker.lv2](https://gitlab.com/OpenMusicKontrollers/tracker.lv2) - A simple tracker for LV2 events
* [OpenMusicKontrollers/moony.lv2](https://gitlab.com/OpenMusicKontrollers/moony.lv2) - realtime Lua as programmable glue in LV2.
  * [Moony Manual](https://openmusickontrollers.gitlab.io/moony.lv2/)
  * [LAC 2017: Moony - rapid prototyping of LV2 (MIDI) event filters in Lua](https://www.youtube.com/watch?v=JdnQcSQiW7Q&list=PLpEMKw8jHgdRA3ydjZvt73q4Nc4W0jvuz&index=31) - video
  * https://github.com/SpotlightKid/moony-lv2-scripts
* https://github.com/jessecrossen/csynth - An LV2 soft-synth instrument where the patches are C++ code.
* [OpenMusicKontrollers/vm.lv2](https://gitlab.com/OpenMusicKontrollers/vm.lv2) - programmable virtual machine LV2 plugin.
* [OpenMusicKontrollers/router.lv2](https://open-music-kontrollers.ch/lv2/router/#) - an atom/audio/CV router LV2 plugin bundle.
* [x42/plumbing.lv2](https://github.com/x42/plumbing.lv2) - small set of plugins for routing audio and MIDI data.
* [OpenMusicKontrollers/notes.lv2](https://github.com/OpenMusicKontrollers/notes.lv2) - store arbitrary notes/metadata/memos about your project.

## Clock & tempo
* [x42/mclk.lv2](https://github.com/x42/mclk.lv2) - MIDI Clock and MIDI realtime-message generator. 
* [OpenMusicKontrollers/link.lv2](https://git.open-music-kontrollers.ch/lv2/link.lv2) - Ableton Link LV2 plugin bundle.

## Synthesis
### Modular
See the [JACK/LV2 CV](https://linuxmusicians.com/viewtopic.php?f=1&t=20701) thread on LinuxMusicians.com for more details.
* [blablack/ams-lv2](https://github.com/blablack/ams-lv2) - port of Alsa Modular Synth internal modules into LV2.
* [Fomp](http://drobilla.net/software/fomp) - an LV2 port of the MCP, VCO, FIL, and WAH plugins by Fons Adriaensen.
* [BLOP-LV2](http://drobilla.net/software/blop-lv2) - port of the BLOP LADSPA plugins by Mike Rawes.
* [moddevices/mod-cv-plugins](https://github.com/moddevices/mod-cv-plugins)
* [BramGiesen/cv-lfo-blender-lv2](https://github.com/BramGiesen/cv-lfo-blender-lv2)
* [ZLFO](https://git.zrythm.org/cgit/zplugins/tree/plugins/lfo) - fully featured LFO for CV-based automation
* [Uhhyou LV2 CVPort Plugins](https://github.com/ryukau/LV2Plugins/tree/master/lv2cvport)
* [omins.lv2](http://git.drobilla.net/cgit.cgi/omins.lv2.git/about) - collection of plugins aimed at modular synthesizers.
* [The Infamous Envelope Follower](http://ssj71.github.io/infamousPlugins/plugs.html#envfollower) - audio to MIDI or CV.
* [linuxmao-org/vcf-lv2](https://github.com/linuxmao-org/vcf-lv2) - port of Matthias Nagorni's VCF plugins.
* [x42/controlfilter.lv2](https://github.com/x42/controlfilter.lv2) - LV2 Control Port Parameter Filters - modular synth blocks

### Subtractive
* [synthv1](https://synthv1.sourceforge.io/) - old-school 4-oscillator subtractive polyphonic synthesizer with stereo fx.
* https://github.com/thunderox/Minaton - A monophonic, subtractive, beefy analogue style bass and lead synth. 
* [amsynth](http://amsynth.github.io/) - easy-to-use with a classic subtractive synthesizer topology.
* [thunderox/triceratops](https://github.com/thunderox/triceratops) - A polyphonic virtual analogue synthesizer plugin.
* [nicoroulet/RaffoSynth](https://github.com/nicoroulet/RaffoSynth) - Minimoog emulator, Rust

### Additive
* [padthv1](https://padthv1.sourceforge.io/) - old-school polyphonic additive synthesizer with stereo fx.
* [The Infamous Cellular Automaton Synth](http://ssj71.github.io/infamousPlugins/plugs.html)
* [IterativeSinCluster](https://github.com/ryukau/LV2Plugins#IterativeSinCluster) - an additive synthesizer, computes 512 sine waves for each note to make tone cluster.

### Wavetable
* [x42/gmsynth.lv2](https://github.com/x42/gmsynth.lv2) - a General MIDI sample player plugin.
* [openAV-Sorcer](http://openavproductions.com/sorcer/) - polyphonic wavetable synth.
* [SGuitar](https://sourceforge.net/projects/sguitar/) - simple guitar rompler in format of LV2 plugin.

### Multimode
* [ZynAddSubFX](http://zynaddsubfx.sourceforge.net/) - fully featured open source software synthesizer.
* [Yoshimi](http://yoshimi.sourceforge.net/) - a software audio synthesizer, originally forked from ZynAddSubFX.
* [Helm](https://tytel.org/helm/) - polyphonic synth with lots of modulation.
* [Surge](https://surge-synthesizer.github.io/) - previously sold as a commercial product, very powerful.
* [timowest/rogue](https://github.com/timowest/rogue) - multimode softsynth.

### FM
* [Dexed](http://asb2m10.github.io/dexed/) - DX7 emulator.

### Chiptune
* [ssj71/reMID.lv2](https://github.com/ssj71/reMID.lv2) - implementation of a MOS8580 6581 SID chip.
* [ngeiswei/zynayumi](https://github.com/ngeiswei/zynayumi) - based on ayumi, a highly precise emulation of the YM2149.
* [jpcima/ADLplug](https://github.com/jpcima/ADLplug) - FM Chip Synthesizer — OPL & OPN.
* [linuxmao-org/VL1-emulator](https://github.com/linuxmao-org/VL1-emulator) - emulation of a Casio VL-Tone VL1 based on code by PolyValens

### Organ
* [DISTRHO/Nekobi](https://github.com/DISTRHO/Nekobi) - Simple single-oscillator synth based on the Roland TB-303.
* [x42/setBfree](https://x42-plugins.com/x42/setBfree) - tonewheel organ.
  * https://github.com/vallsv/setbfree-controller.lv2 - LV2 controller to tune setBFree synthetizer
* [sampov2/foo-yc20](https://github.com/sampov2/foo-yc20) - Faust implementation of a 1969 designed Yamaha combo organ, the YC-20.
* [Jools64/Hammond-Novachord](https://github.com/Jools64/Hammond-Novachord-LV2-Plugin) - attempts to emulate the sound of the Hammond Novachord.

### Modelled
* [DISTRHO/Kars](https://github.com/DISTRHO/Kars) - simple karplus-strong plucked string synth.
* [jpcima/string-machine](https://github.com/jpcima/string-machine) - Digital model of electronic string ensemble instrument
* [timowest/flute-lv2](https://github.com/timowest/flute-lv2) - waveguide based physical flute model.
* [linuxmao-org/WaveNetVA](https://github.com/linuxmao-org/WaveNetVA) - feed-forward WaveNet for black-box virtual analog modeling, implemented using JUCE.
* [Pianoteq 6](https://www.modartt.com/pianoteq) - commercial physically modelled virtual instruments.

### Granular
* [DISTRHO/argotlunar](https://github.com/DISTRHO/DISTRHO-Ports-Extra/tree/master/ports/argotlunar)
* [kneitinger/syncrose](https://github.com/kneitinger/syncrose)

### Various / to sort
* [jeremysalwen/So-synth-LV2](https://github.com/jeremysalwen/So-synth-LV2) - ports of 50m30n3's synthesizers.
* [linuxmao-org/Minicomputer](https://github.com/linuxmao-org/Minicomputer) - makes experimental electronic sounds for industrial, glitch and IDM.
* [falkTX/Paraphrasis](https://github.com/falkTX/Paraphrasis) - spectral modelling synthesizer.
* [milasudril/happychords](https://github.com/milasudril/happychords) - for producing electronic dance hooks.
* [magnusjonsson/qin](https://github.com/magnusjonsson/qin) - for plucking and striking sounds.
* [Themaister/airsynth](https://github.com/Themaister/airsynth) - simple polyphonic softsynth.
* [shanipribadi/bytes](https://github.com/shanipribadi/bytes) - four oscillators, 1-bit wavetables and hard sync.
* [brummer10/Xmonk.lv2](https://github.com/brummer10/Xmonk.lv2) - simple sound generator to have some fun with.
* [ryukau/SyncSawSynth](https://github.com/ryukau/LV2Plugins#SyncSawSynth) - a synthesizer with up to 10th order PTR sawtooth oscillator.
* [ryukau/TrapezoidSynth](https://github.com/ryukau/LV2Plugins#TrapezoidSynth) - a monophonic synthesizer equipped with trapezoid oscillator made from a 5th order PTR ramp function.
* [The Newtonator](http://newtonator.sourceforge.net/)
* https://github.com/switryk/punk-console.lv2 - Atari Punk Console LV2 plugin
* [linuxmao-org/EVALUA](https://github.com/linuxmao-org/EVALUA) - based on evaluation of math expressions, similar to the one-liner generative music C programs.
* [Auburn Sounds](https://www.auburnsounds.com)	- commercial
* [Cut Through Recordings](https://www.cutthroughrecordings.com/store) - commercial

## Drum synth
* [Geonkick](https://gitlab.com/geontime/geonkick) - percussion synthesizer.
* [ryukau/WaveCymbal](https://github.com/ryukau/LV2Plugins#fdncymbal) - a banded wave-guide synthesizer and an attempt to make cymbal sounds.
* [ryukau/FDNCymbal](https://github.com/ryukau/LV2Plugins#fdncymbal) - sounds like hitting a metal plate.
* [Stegosaurus](https://github.com/thunderox/stegosaurus) - drum synth.

## Test signal
* [x42/testsignal.lv2](https://github.com/x42/testsignal.lv2) - test-signals with 9 operation modes. C
* [upachler/lv2-signal-gen](https://github.com/upachler/lv2-signal-gen) - generates a sine wave with variable frequency. Rust.
* [jkbd/lv2osc](https://github.com/jkbd/lv2osc) - simple LV2 osc example in C++.

## Metronome
* [CAPS Click](http://quitte.de/dsp/caps.html#Click) - A sample-accurate metronome.

## Sampler
* [live-cue](https://github.com/PatrickStephansen/live-cue) - for triggering long samples.
* [handrumr.lv2](https://github.com/jhammen/handrumr.lv2) - config stored as JSON.
* [samplv1](https://samplv1.sourceforge.io/samplv1-index.html) - an old-school all-digital polyphonic sampler synthesizer with stereo fx.
* [drumkv1](https://drumkv1.sourceforge.io/) - an old-school all-digital drum-kit sampler synthesizer with stereo fx.
* [openAV-Fabla](http://openavproductions.com/fabla/) - drum sampler plugin instrument.
* [ninjas2](https://github.com/rghvdberg/ninjas2) - rewrite of Ninjas sample slicer.
* [beatslash-lv2](http://web.archive.org/web/20150801164612/https://objectivewave.wordpress.com/beatslash-lv2) (has CV support)

## Sample banks
* [LinuxSampler](https://www.linuxsampler.org) - SoundFont sampler with high stability, efficiency and very low latency.
* [DrumGizmo](https://www.drumgizmo.org/wiki/doku.php?id=about) - an open source, multichannel, multilayered, cross-platform drum plugin and stand-alone application.
* https://github.com/nicklan/drmr - sampler plugin that (currently) plays hydrogen drum kits 
* [hydrumkit](https://git.autistici.org/ale/hydrumkit) - a simple LV2 sampler that reads Hydrogen drumkits.
* [Composite Sampler](http://riggable.com/composite/plugins/sampler/1/) - IDI-controllable sampler, best suited for drum samples and supports Hydrogen drumkits
* https://github.com/klem23/helium - for playing Hydrogen drumkits
* https://github.com/falkTX/FluidPlug - SoundFonts as LV2 plugins via FluidSynth
* https://github.com/jmage619/jmage-sampler - plays samples in SFZ or JMZ format, stored in memory.
* [x42 ALV Drumkits](http://x42-plugins.com/x42/x42-avldrums) - drum sample player plugin dedicated to Glen MacArthur's AVLdrums.
* [sfizz](https://github.com/sfztools/sfizz) - SFZ sampler.

## Looping
* https://github.com/ssj71/loopor - Looper plugin specifically for the Mod Duo pedal board.
* https://github.com/moddevices/sooperlooper-lv2-plugin - LV2 version of the old LADSPA SooperLooper plugin.
* https://gitlab.com/OpenMusicKontrollers/orbit.lv2 - LV2 Event Looper.
* https://github.com/devcurmudgeon/alo - primarily targeted at the MOD Duo.
* [GxLiveLooper.lv2](https://linuxmusicians.com/viewtopic.php?t=12991) - a basic, 4 tape loop machine, to record/play loops forward or backwards.

## MIDI
* [OMK Midi Matrix](https://open-music-kontrollers.ch/lv2/midi_matrix/) - An LV2 MIDI channel matrix patcher
* [x42 Onset Trigger](http://x42-plugins.com/x42/x42-onsettrigger) - audio to MIDI, for kick drum doubling or replacement.
* https://github.com/metachronica/audio-dsp-midi-trigger - generates MIDI notes by detected audio signal peaks.
* [x42 Midifilter.lv2](http://x42.github.io/midifilter.lv2/) - a collection of MIDI data filters.
* https://github.com/SpotlightKid/midiomatic - collection of MIDI filter, generator and processor plugins.
* [x42 Rule Based MIDI Filter](https://x42-plugins.com/x42/x42-midimap) - rule based MIDI mapper.
* https://github.com/blablack/midimsg-lv2 - collection of basic plugins to translate MIDI messages to usable values.
* https://github.com/morbidrsa/humanizer.lv2 - adds a random value between -20 and 20 to velocity with with probability of 50%.
* [ZChordz](https://gitlab.com/alextee/zchordz) - maps the chords of a whole Minor or Major scale onto the white keys of a piano keyboard, comes with Zrythm.
* [QMidiArp](http://qmidiarp.sourceforge.net/qmidiarp_doc_en.html) - A MIDI Arpeggiator, Step Sequencer and Controller LFO
* https://github.com/moddevices/mod-arpeggiator-lv2 - an LV2 arpeggiator from BramGiesen of MOD Devices
* https://github.com/johanberntsson/simple-arpeggiator-lv2
* https://github.com/nickolas360/midislide - allows you to use slide notes with plugins that accept MIDI input.
* https://github.com/Volcomix/guitarswitch - enable Guitar articulations on Midi notes.

## Sequencer
* [x42 stepseq.lv2](http://x42-plugins.com/x42/x42-stepseq-8x8) - simple step sequencer for moddevices.com.
* [BSEQuencer](https://github.com/sjaehn/BSEQuencer) - multi channel MIDI step sequencer.
* [MOD Phrase-Sequencer.lv2 / Step-Sequencer.lv2](https://github.com/moddevices/mod-midi-sequencers)
* https://github.com/x42/midigen.lv2 - LV2 MIDI Test Sequence Generator.

## Volume & mixers
* https://github.com/x42/xfade.lv2 - stereo cross-fading 2 x 2 input channels to 2 output channels.
* [x42 blance.lv2](http://x42-plugins.com/x42/x42-balance) - stereo balance control with optional per channel delay.
* [x42 stereoroute.lv2](http://x42-plugins.com/x42/x42-stereoroute) - versatile stereo to mono downmix utility.
* https://github.com/sonejostudios/LiveFader - a very simple stereo passive volume fader.
* https://github.com/sonejostudios/StereoKnot - simple stereo through with volume slider.
* https://github.com/sonejostudios/AudioThrough16 - very simple 16-channel audio through.
* https://github.com/sonejostudios/StereoSwitch - stereo switch (send stereo signal to output A or to output B).
* https://github.com/sonejostudios/ABswitchStereo - Stereo source comparison tool.
* https://github.com/sonejostudios/Mixer4x - simple 4-channel stereo mixer.
* https://github.com/sonejostudios/LiveMixer - Stereo Mixer Strip with 2 Aux Sends (post Fader).
* https://github.com/sonejostudios/XYMatrix - XY surround matrix for one source (mono Input) with 4 Outputs (Left, Right, Surround Left, Surround Right) and Position Lock.
* https://github.com/moddevices/mod-volume-lv2 - mono and stereo signal volume plugins.
* https://github.com/MrBollie/bolliefader.lv2 - Stereo Fader Plugin for MOD Duo
* https://github.com/nickolas360/ampmod - a customizable amplifier plugin intended to be used with automation.
* https://github.com/unclechu/lv2-stereo-mixer - for stereo-signal manipulation.
* https://github.com/johnflynnjohnflynn/BalanceGain - Stepped gain audio plugin for Balance Mastering.
* https://github.com/johnflynnjohnflynn/BalanceWidth - Stepped stereo width plugin for Balance Mastering.
* https://github.com/ycollet/vopa - Volume Panning Midi CC controllable LV2 plugin.
* https://github.com/x42/mixtri.lv2 - a matrix mixer and trigger processor intended to be used with the oscilloscope.
* https://github.com/x42/matrixmixer.lv2 - matrixmixer.lv2 is a matrix mixer.
* https://github.com/Houston4444/plujain-channelb - a mono switchbox with one input and two outputs.
* https://github.com/Houston4444/plujain-plugins - utility plugins for fading between channels.	
* https://github.com/io7m/xswitch - Audio switch LV2 plugin
* https://github.com/jeremysalwen/kn0ck0ut-LV2 - takes two mono 44.1KHz inputs and spectrally subtracts one from the other to create 'acapellas'.
* https://github.com/sboukortt/intersect-lv2 - given a stereo audio stream, “expands” it to three channels.
* https://github.com/kronihias/ambix - cross-platform Ambisonic plug-ins.
* https://github.com/nettings/sm.lv2 - A simple speaker management LV2 plugin with global master volume and per-channel trim, delay, and low-shelf.
* https://gitlab.com/OpenMusicKontrollers/monitors.lv2

## Metering & visuals
* [K-Meter](http://www.mzuther.de/en/software/kmeter) - implementation of a K-System meter according to Bob Katz’ specifications., supports mono, stereo and 5.1 surround sound signals, average reads either RMS or ITU BS.1770-1 levels.
* [traKmeter](http://www.mzuther.de/en/software/trakmeter/) - loudness meter for tracking and levels (gain staging).
* [x42 Meters](https://github.com/x42/meters.lv2) - collection of audio-level meters with GUI in LV2 plugin format.
* [x42 Scope](http://x42-plugins.com/x42/x42-scope) - simple audio oscilloscope with variable time scale, triggering, cursors and numeric readout.
* [x42 Spectrogram](http://x42-plugins.com/x42/x42-spectra)
* [Wolf Spectrum](https://github.com/pdesaulniers/wolf-spectrum) - real-time 2D spectrogram plugin (LV2, VST and JACK).
* [DISTRHO glBars](https://github.com/DISTRHO/glBars) - an OpenGL bars visualization plugin.
* [DISTRHO ProM](https://github.com/DISTRHO/ProM/) - LV2 plugin of [ProjectM](https://github.com/projectM-visualizer/projectm)

## Recording
* https://github.com/brummer10/screcord.lv2 - a capture plugin.
* https://github.com/tdufret/jamRecord.lv2 - jam session recorder to only keep on file the last x minutes of a jam.
* https://github.com/nickolas360/freeze - for freezing tracks in a digital audio workstation—that is, temporarily rendering a track as audio to reduce CPU/DSP load.
* https://github.com/onkelDead/tascam.lv2 - LV2 plugin to control Tascam US-16x08 interface via cutsom alsa driver

## Processing & FX
* [x42 Instrument Tuna](http://x42-plugins.com/x42/x42-tuner) - musical instrument tuner with strobe characteristics in LV2 plugin format.
* https://github.com/badosu/simple_filter.lv2 - 2nd order Butterworth Filter. C.
* https://github.com/nilninull/bs2b-lv2 - Bauer stereophonic-to-binaural DSP library.
* https://github.com/pdesaulniers/wolf-shaper - waveshaper plugin w/ spline-based graph editor.	
* https://github.com/nickolas360/waveshaper - powerful LV2 waveshaper plugin.
* https://github.com/johannes-mueller/envolvigo - transient designer plugin in LV2 format, made with rust-lv2.
* https://github.com/sjaehn/BShapr - beat / envelope shaper.
* https://github.com/sjaehn/BSlizr - sequenced audio slicing ("step sequencer effect").
* https://github.com/jeremysalwen/Stutter-LV2
* https://github.com/BramGiesen/ringModulator_lv2 - A simple LV2 ringmodulator plugin
* https://github.com/jpcima/stone-phaser - classic analog phaser effect, made with DPF and Faust
* https://github.com/jkbd/scannervibrato - tonewheel organ Chorus/Vibrato modulation.
* https://github.com/Houston4444/plujain-ramp - rhythmic tremolo.
* [x42 Whirl Speaker](http://x42-plugins.com/x42/x42-whirl) - imitate the sound and properties of the electromechanical rotating speaker.
* [The Infamous Power Cut](https://ssj71.github.io/infamousPlugins/plugs.html#powercut) - tape stop effect.
* [The Infamous Power Up](http://ssj71.github.io/infamousPlugins/plugs.html#powerup) - tape start effect.
* https://github.com/St3pan0va/p0ss3ss0r-lv2 - effect with a unique audio engine.
* https://github.com/sadko4u/tamgamp.lv2 - a guitar amp simulator
* https://github.com/JWBverheesen/cabinet-simulator - a cabinet simulator
* https://github.com/VeJa-Plugins/Cabinet-Simulator
* https://github.com/VeJa-Plugins/Bass-Cabinets
* https://github.com/VeJa-Plugins/Marshall-1960 - with selectable microphones, distance towards the speaker and axis angle
* https://github.com/Anchakor/Ankh-Plugins - distortion, 3-band distortion, 4-band compressor plugins.
* https://github.com/olegkapitonov/Kapitonov-Plugins-Pack - Set of plugins for guitar sound processing.
* https://github.com/danilobellini/hexd-plugins-lv2 - simple LV2 plugins written in C based on the hexd.h macros.
* [The Infamous Stuck](http://ssj71.github.io/infamousPlugins/plugs.html#stuck) - clone of the electro-harmonix freeze.
* [The Infamous Duffer](http://ssj71.github.io/infamousPlugins/plugs.html#duffer)
* [The Infamous Lush Life](http://ssj71.github.io/infamousPlugins/plugs.html#lushlife)
* https://github.com/adct-the-experimenter/import-audio-DAW-BAE - export audio to Binaural Audio Editor sound tracks from your favourite DAW.
* [linuxmao-org/surge-fx](https://github.com/linuxmao-org/surge-fx) - Surge FX as a separate plugin, built with JUCE.

## Compression etc.
* [x42 Compressor](http://x42-plugins.com/x42/x42-compressor) - dynamic audio range compressor inspired by Adriaensen's zita-dc1.
* [x42 Digital Peak Limiter](http://x42-plugins.com/x42/x42-limiter) - look-ahead digital peak limiter based on Fons Adriaensen's DPL-1.
* [Molot](https://sourceforge.net/projects/molot/) - port of the Molot Lite compressor. 
* [Auburn Sounds Couture](https://www.auburnsounds.com/products/Couture.html) - Transient Designer
* [mzuther/Squeezer](https://github.com/mzuther/Squeezer) - Flexible general-purpose compressor with a touch of citrus

## Equalisation
* [x42 Equalizer](http://x42-plugins.com/x42/x42-eq) - x42-eq (aka fil4.lv2)
* [EQ10Q](http://eq10q.sourceforge.net/?page_id=96)
* https://github.com/brummer10/GxMatchEQ.lv2 - matching equalizer, applies EQ curve from one source to a other source.
* https://github.com/QuentinFAIDIDE/FutureLowCut - Old Low-Cut LV2 Audio Filter Plugin
* https://github.com/QuentinFAIDIDE/FutureEqualizer - equalizer with a funny harmonic boost function.

## Gate
* [abGate](https://abgate.sourceforge.io/) - LV2 noise gate plugin

## Denoise
* https://github.com/lucianodato/noise-repellent - broadband noise reduction.
* https://github.com/lucianodato/speech-denoiser - speech denoise based on RNNoise library.
* https://github.com/werman/noise-suppression-for-voice - based on Xiph's RNNoise

## Reverb & convolution
* https://github.com/michaelwillis/dragonfly-reverb - a concert hall reverb and a room reverb.
* [DISTRHO/MVerb](https://github.com/DISTRHO/MVerb)
* [kushview/roboverb](https://github.com/kushview/roboverb) - Interstellar Reverb.
* https://auburnsounds.com/products/Panagement.html - Binaural Realistic Reverb
* [linuxmao-org/fogpad](https://github.com/linuxmao-org/fogpad) - reflections can be frozen, filtered, pitch shifted and ultimately disintegrated
* [Anchakor/ir.lv2](https://github.com/Anchakor/ir.lv2)  - impulse response (convolution) plugin (for reverb and cabinet simulation).
* [x42 Convo.lv2](http://x42-plugins.com/x42/x42-convolver) - no frills zero latency convolution engine.
* [x42 Zeroconvo.lv2](http://x42-plugins.com/x42/x42-zconvolver) - two variants: zero configuration options (IRs are only available via presets), zero latency and user-loadable IRs with gain controls.
* [polyeffects/polyconvo.lv2](https://github.com/polyeffects/polyconvo.lv2) - zeroconvolv2 to allow patch file setting and gain control

## Delay
* [MrBollie/bolliedelay.lv2](https://github.com/MrBollie/bolliedelay.lv2)
* [MrBollie/bolliedelayxt.lv2](https://github.com/MrBollie/bolliedelayxt.lv2)
* [ryukau/SevenDelay](https://github.com/ryukau/LV2Plugins#SevenDelay) - 7th order lagrange fractional delay, 7 times oversampled.
* [linuxmao-org/regrader](https://github.com/linuxmao-org/regrader) - delay repeats degrade in resolution

## Sound retainer
* [MrBollie/bollieretain.lv2](https://github.com/MrBollie/bollieretain.lv2) - sound retainer.

## Chorus
* https://github.com/Umcaruje/tfchorus - port of TF Chorus.
* https://github.com/SpotlightKid/ykchorus - based on DSP code by Togu Audio Line (TAL).
* https://github.com/jpcima/ensemble-chorus - digital model of electronic string ensemble chorus.

## Distortion, bitcrush etc.
* https://github.com/pdesaulniers/misstortion - LV2 fork of Misstortion which does its best to be like Logic's Clip Distortion.
* https://github.com/grejppi/bitrot
* https://github.com/blablack/deteriorate-lv2 - a set of plugins to deteriorate the sound quality.
* https://github.com/x42/bitfilter.lv2
* https://github.com/jpcima/quadrafuzz - Multi-band fuzz distortion plugin
* https://github.com/LiamLombard/DS1.lv2 - Simulates a Boss DS1 distortion pedal.
* [The Infamous Hip2b](http://ssj71.github.io/infamousPlugins/plugs.html#hip2b)
* [The Infamous Cheap Distortion](http://ssj71.github.io/infamousPlugins/plugs.html#cheapdist)
* [Jk-drive](http://hotguac.github.io/jk-drive/) - basic wave shaping distortion with 2x oversampling, produces both even and odd order hamonic distortion.
* https://github.com/unclechu/lv2-ladspa-bit-crusher
* https://github.com/flappix/pepperpeter - Peppery LV2 distortion plugin
* https://github.com/jatinchowdhury18/AnalogTapeModel - Physical modelling signal processing for analog tape recording.

## Pitch shifting
* [x42 Auto Tune.lv2](http://x42-plugins.com/x42/x42-autotune) - an auto-tuner based on Fons Adriaensen's zita-at1.
* [Auburn Sounds Graillon](https://www.auburnsounds.com/products/Graillon.html) - Free autotune with spectral pitch-shifting.
* https://github.com/jeremysalwen/TalentedHack - port of Tom Baran's Autotalent with added features and improved performance.
* [VocProc](https://hyperglitch.com/dev/VocProc) - pitch shifting (with or without formant correction), vocoding, automatic pitch correction and harmonizing of singing voice.
* [The Infamous EWham](http://ssj71.github.io/infamousPlugins/plugs.html#ewham) - version of a pitch shifter.
* https://github.com/moddevices/mod-pitchshifter - pitch Shifter developed by mod team.
* https://github.com/x42/repitch.lv2 - Counterbalance pitch when vari-speeding

## Feature detection
* https://github.com/dsheeler/harmonizer.lv2 - note detection using aubio.

## Streaming
* https://github.com/Studio-Link/overlay-lv2 - Studio Link - Linux LV2 VoIP/AoIP Plugin.

# Packaging
* [DebianMultimedia/Policy/LV2 - Debian Wiki](https://wiki.debian.org/DebianMultimedia/Policy/LV2) - describes the packaging of LV2 core specification within the Debian GNU/Linux distribution and the policy requirements for packaged LV2 hosts, plugins and extensions.

# Related information
## History
From late 2006, nedko [worked](https://repo.or.cz/zyn.git/shortlog/HEAD?pg=2) on probably the first (now defunct) LV2 host [zynjacku](http://web.archive.org/web/20091220220352/http://home.gna.org/zynjacku/) and the (also defunct) zynadd.lv2 plugin. [ll-plugins](http://ll-plugins.nongnu.org) were one of the very first plugins, with its [custom MIDI](http://ll-plugins.nongnu.org/lv2/ext/midimap/) spec. Ardour, Carla and Ingen are the oldest hosts that are still actively developed today. The LV2core documentation was first published 2008-02-10, LV2 "version 8", aka 1.0.0. The pre-Git SVN history was not migrated.

* LWN.net: [LV2 Released](https://lwn.net/Articles/264823/) - Wed, 09 Jan 2008
* [LV2 1.0 released, what’s next?](https://libregraphicsworld.org/blog/entry/lv2-1-0-released-what-is-next) - interview with drobilla in 2012.
* [drobilla.net : New LV2 host implementation stack](https://drobilla.net/2011/05/25/new-lv2-host-implementation-stack.html)


## Other
* [Sonoj 2019: Past, Present and Future of the JACK Audio Connection Kit](https://www.youtube.com/watch?v=Zpvkn8DOScI) - talk by Filipe Coelho (falkTX)
* [Linux support \[help wanted\] · Issue #105 · iPlug2/iPlug2](https://github.com/iPlug2/iPlug2/issues/105) - regarding framework support for LV2 vs VST3 vs VST2
* [fontaudio](https://github.com/fefanto/fontaudio) - font icon toolkit with LV2 glyph

# Issues / disadvantages?
* The examples still use GTK which is not recommended these days
* No changing number of ports after starting an LV2 plugin
* No control ramp extension (yet)
* The order that hosts handle multiple plugin UIs is undefined
* User directory is $HOME/.lv2, not $HOME/.local/lib/lv2
* Turtle, even though it's not XML in that it was made to be human readable, still puts some developers off. If [N3](https://en.wikipedia.org/wiki/Notation3) were rigerous and had low-level libraries available, it would be a better fit for LV2 in the context of LV2 presets, but it isn't and there aren't. If there were a JSON-LD library written in C, that may be a part of a still supposed "LV3" library ecosystem
* Most plugins don't maintain a Turtle web presence for their uri., so data isn't "Linked" like the semantic web
* Differing host UX affects how plugins develop. Some routing graphs show control ports, some don't
* There exist differing conventions regarding CV normalisation (AMS vs MOD)
* Relational/semantic aspect of plugin metadata isn't leveraged (use of properties like minimum, maximum and unit)