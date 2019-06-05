# Use VSTs in Tidal

These steps are not specific to Tidal usage, apart from details related to sound buses and adding the VST instrument as midi in Tidal sound library. You could use them if you wanted to use SuperCollider only.

* [Boilderplate](#boilerplate)
* [VSTPlugin and VSTPluginController](#vstplugin-and-vstplugincontroller)
* [FX/vstPlugin.scd](#fxvstpluginscd)
  * [Insert VSTs](#insert-vsts)
  * [Master Effect](#master-effect)
  * [Effect Chains](#effect-chains)
  * [Single Effects](#single-effects)
  * [Instrument](#instrument)
  * [Mapping Parameters](#mapping-parameters)
* [Instrument Parameters](#instrument-parameters)
* [Learn more](#learn-more)

---

## Boilerplate

### VST Plugin Extension

> This project allows you to use VST plugins in Pd and SuperCollider on Windows, MacOS and Linux.
It includes a Pd external called "vstplugin~" and a SuperCollider UGen called "VSTPlugin" (+ various SC classes).

Go [here](https://git.iem.at/pd/vstplugin/) and follow their instructions on how to build it.

### LinVST and Wine

If you use Linux and want to use Windows VSTs you can have them using [LinVST](https://git.iem.at/pd/vstplugin/) + [Wine](#https://www.winehq.org/). Click on the links and follow their instructions.

My Linux distro (Ubuntu Studio 18.04) already have Wine all setup in it, so I didn't have to set it myself. Check if yours also have it. This will greatly simplify this step for you.

To install a VST execute `wine your-downloaded-vst-installer.exe`  
Pay atention on where it will be installed, you will need this path later when opening the VST, like here:  
`~eqOrb0.open( "/home/gilfuser/.wine/drive_c/Program Files/Steinberg/VSTPlugins/TDR Nova.so")`

[go to top](#use-vsts-in-tidal)

---

## VSTPlugin and VSTPluginController

### VSTPlugin

#### load VST plugins as UGens

> NOTE: VST3 plugins are not supported (yet)!

Take a look at the SuperCollider Help System to learn more about it:  
`Ctrl+Shift+D+VSTPlugin`

### VSTPluginController

#### Client-side representation of a VSTPlugin UGen instance

I recommend you to take a look at the SuperCollider Help System to have a good understanding of what it does and how to use it:  
`Ctrl+Shift+D+VSTPluginController`

[go to top](#use-vsts-in-tidal)

---

## **[FX/vstPlugin.scd](https://github.com/gilfuser/livecode-this/blob/master/FX/vstPlugin.scd)**

### VARIABLE CREATION WARNING

In this file six **Control Buses** are created and mapped to reverbs parameters to allow Tidal to control them.  
They reappear in the file [interface/tidal_set_FX.scd](https://github.com/gilfuser/livecode-this/blob/master/interface/tidal_set_FX.scd)

`~vwet` `~vdry` `~vdelay` `~vsize` `~vlocut` `~vhicut`

### VARIABLE DEPENDENCY WARNING

`~dirt` `q.orb0` `q.orb1` `q.orb2` `q.orb3`  
created in [interface/superDirt_startup.scd](https://github.com/gilfuser/livecode-this/blob/master/interface/superDirt_startup.scd)

### Insert VSTs

> I just followed the examples in the **VSTPluginController** SC Help System

The VSTs are being used in different ways:

* **master effect** - a compressor
* **effect chains** - with EQ and reverb
* **single effects** - reverb
* **instrument** - a synth

All the effects are **Synths** of one **SynthDef**

```supercollider
SynthDef(\insertVst, { | bus |
  ReplaceOut.ar(bus, VSTPlugin.ar( In.ar(bus, ~dirt.numChannels), ~dirt.numChannels ));
}).add;
```

This is the **SynthDef** for the instrument:

```supercollider
SynthDef(\vst_istrument, {arg out;
  OffsetOut.ar(out, VSTPlugin.ar(nil, ~dirt.numChannels));
}).add;
```

Note that there's no sound input in the VSTPlugin (`nil`)

[go to top](#use-vsts-in-tidal)

#### Master Effect

**[Molot Compressor](https://vladgsound.wordpress.com/plugins/molot/)**

> the compressor with character

It runs in a [group](http://doc.sccode.org/Classes/Group.html) (`~masterFxGroup`) created after the default group to get all the sounds.

#### Effect Chains

[NOVA 8 Band EQ](https://www.tokyodawn.net/tdr-nova/) + [TAL-Reverb-3](https://tal-software.com/products/tal-reverb)

The EQ, the first in the chain replaces the sound of the orbits dry buses, e.g. `q.orb0.dryBus`  
The buses numbers are chosen automatically by SuperDirt

It runs in the orbits groups, like `q.orb0.group`

The second effect in the chain, the reverb uses the first as target, e.g. `~eqOrb0.synth`

#### Single Effects

TAL-Reverb-3

Again replaces the orbit dry bus and runs inside its group

#### Instrument

[Phosycon](https://d16.pl/phoscyon)

> It's not free. Sorry. If dont't want to spend any money stick with:

[TAL-NoiseMaker](https://tal-software.com/products/tal-noisemaker)

I'm using orbit 2 and 3 dry buses as outputs, but it could be any others, including both instruments in the same one.

After creating the synth **add it as midi to Tidal** with e.g.
`~dirt.soundLibrary.addMIDI(\acid, ~acid.midi);` where `~acid` is the VSTPluginController. So, will you will be able to play it in Tidal like any instrument like so:

```haskell
p 1 $ "acid"
```

[go to top](#use-vsts-in-tidal)

---

### Mapping Parameters

As I told at the *variable creation warning*, six [control buses](http://doc.sccode.org/Classes/Bus.html#*control) are created to interface the control of Tidal of six parameters of the reverbs. Each with four channels, one for each of the four revers created, one for each of the four orbits.

```supercollider
~vwet = Bus.control(s, 4);
~vdry = Bus.control(s, 4);
~vdelay = Bus.control(s, 4);
~vsize = Bus.control(s, 4);
~vlocut = Bus.control(s, 4);
~vhicut = Bus.control(s, 4);
```

The verbs parameters are mapped to the control buses using their paramenters numbers and a subBus index that correspond to their orbits indexes (just to keep everithing aligned).

For the reverb in orbit 0:

```supercollider
~verbOrb0.map(1, ~vwet.subBus(0));
~verbOrb0.map(2, ~vdry.subBus(0));
~verbOrb0.map(3, ~vdelay.subBus(0));
~verbOrb0.map(4, ~vsize.subBus(0));
~verbOrb0.map(5, ~vlocut.subBus(0));
~verbOrb0.map(6, ~vhicut.subBus(0));
```

To find the parameters numbers I opened a gui of a reverb and took note of them (although there must be a better way).  
`~verbOrb0.gui`

**THE COUNTER-PARTS to make this magic happens are in [interface/tidal_set_FX.scd](https://github.com/gilfuser/livecode-this/blob/master/interface/tidal_set_FX.scd) and in [Tidal.ghci](#https://github.com/gilfuser/livecode-this/blob/master/Tidal.ghci)**

In the former with this part:

```supercollider
{ \vwet } { ~vwet.setPairs( q.vstorb.asInteger, msg[i+1].asFloat ) }
{ \vdry } { ~vdry.setPairs( q.vstorb.asInteger, msg[i+1].asFloat ) }
{ \vdelay } { ~vdelay.setPairs(q.vstorb.asInteger, msg[i+1].asFloat ) }
{ \vsize } { ~vsize.setPairs( q.vstorb.asInteger, msg[i+1].asFloat ) }
{ \vlocut } { ~vlocut.setPairs(q.vstorb.asInteger, msg[i+1].asFloat ) }
{ \vhicut } { ~vhicut.setPairs( q.vstorb.asInteger, msg[i+1].asFloat ) }
```

For the latter with this:

```haskell
vwet = pF "vwet"
vdry = pF "vdry"
vdelay = pF "vdelay"
vsize = pF "vsize"
vlocut = pF "vlocut"
vhicut = pF "vhicut"
```

You will understand this better and in context after reading the pages [set FX from Tidal](https://github.com/gilfuser/livecode-this/wiki/set-fx-from-tidal) and [config file](https://github.com/gilfuser/livecode-this/wiki/Config-File)

[go to top](#use-vsts-in-tidal)

---

### Instrument Parameters

![instrument gui and editor](images/vst-instrument-params.png)

Like the VST effects, the best way I found to find the parameters I want to tweak and their numbers is opening both the instrument gui and aditor at the same time: `~talnoise.gui` (which is the QT interface) and `~talnoise.editor` (the native VST GUI)

#### MAC users are advised in the VSTPlugin repository website to not let the *editor* opened while live-coding, but there's no problem to use here and close it afterwards

> ...  
On MacOS, however, because of technical limitations the GUI must run on the main thread1 - which happens to be the audio thread in Pd...  
Until we've found a better solution, macOS users are adviced to keep native GUI windows closed in low-latency realtime situations to avoid audio hick-ups.

Find the parameter you'd like to play with, take its number.

**Enable MIDI Learn or MIDI Map in the editor (native VST GUI)**  
**Move The fader or knob of the parameter you choose**

Open Tidal and play the synth

```haskell
p 1 $ "talnoise"
```

Now use the parameter's number here:

```haskell
once $ ccv 11 # ccn 1 # "talnoise"
```

Now your parameter is mapped. Just don't play with the parameters and play notes in the same pattern.

As soon as you have mapped all the parameters all the parameters you want **don't forget** to save it.  
This will be done in the native GUI. The name of the button and interface to do it varies.  
In Tal-NoiseMaker it calls **Save Preset** and you'll have to load it everytime you open it.
In Phosycon is in **Options/Midi Control in a floppy-disk icon** and you don't need to load it everytime you use if you check **Default map** and point to the preset you saved.

### Learn more

[SuperDirt_MIDI_Tutorial](https://tidalcycles.org/index.php/SuperDirt_MIDI_Tutorial)

#### SuperCollider Help System for **VSTPlugin** and **VSTPluginController**

In SC-IDE press `Ctrl+Shift+D` and type VSTPlugin or VSTPluginController. Or, if you have them already written, click over and press `Ctrl+d`

[go to top](#use-vsts-in-tidal)