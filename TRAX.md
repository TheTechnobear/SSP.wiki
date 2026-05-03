# TRAX 

Trax was create a a more 'performance oriented' virtual modular.
Synthor has fantastic flexibilty, you can link anything to anything.
But like real modular (e.g. Eurorack) patches can get to be a sea of wires (that the fun - right?)

I wanted to create something that was stil flexible, but a little more organised around familar concepts, 
like Tracks of a DAW, where it contains 'chains' of plugins, adn the mixer is central to the organisation.
(similar to what I created for the Organelle with Orac)

so Trax became an alternative host, running the same plugins as Synthor, but with a different focus.



Trax may be run as a plugin with Synthor (on the SSP), or as a standalone application via TraxHost
at this time, it functions identically in both scenarios.

the reason, the XMX cannot run trax as a plugin, is simply beause there are not enough button gestures, 
to work nicely within synthor. its not a technical limitaton.


## Trax standalone for XMX 
This will be replaced by TB Apps when it is released..

[trax xmx](https://www.dropbox.com/scl/fi/1pqakqn4s50r1sng969vj/traxhost_xmx.zip?rlkey=8saflus74nyhpigcv4291h80q&st=bck37uil&dl=0)
note: this does NOT include the TB Plugin you must install this first 

**important note:**
READ the how to install before attempting to install, it must be follow precisely.
failure to do so, may make your XMX unable to boot, and you will need to rewrite the sdcard using the factory image



## Usage

[video showing how to use track](https://youtu.be/prO46OGmGwA?si=tvHWddtIq5tRlI7W)

please watch, as Trax whilst easy to use, uses some 'long press' on buttons to access features, that you will not 'guess' intuitively ;) 

note: its in the second part, the SSP usage is identical. 

## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/TRAX](https://github.com/TheTechnobear/SSP/wiki/TRAX)
* Forum - [https://forum.percussa.com/t/trax-by-thetechnobear](https://forum.percussa.com/t/trax-by-thetechnobear)


## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear

## Parameters
none

## Inputs
|Name | Desc|
|---|---|
|In 1-8| 8 inputs|

## Outputs
|Name | Desc|
|---|---|
|Out 1-2| 2 outputs|


in standalone use, the inputs and outputs are automatically connected to the hardware jacks by TraxHost


## General Usage 
note: this does not detail how to use TRAX or its UI, see above video for example of usage.

Trax is a virtual modular that was designed for the XMX, with a small form factor.
I designed it more with performance in mind, and focused around 'tracks', each containing up to 8 modules.
Each track has up to 8 inputs, and has a stereo output.

In some ways its similar to DAW with device chains on a track, 
However, the main difference being a device chain in a DAW is usually very linear, and usually focus around stereo audio.
whereas Trax takes a modular approach allowing devices within a track to be freely patched.

The main principle here is a little less flexibility in the virtual module aspects to help usability in a limited form factor.
but being a bit more flexible that a mixer with chain.


## Tips
My preference is to use Trax for FX, a kind of virtual modular mixer.

Midi learn is widely used to help add some (external) hands on control.

## Limitations 

### Threading
Trax has its own threading model. It makes each 'track' run in a separate thread/core.
this means the ordering/timing of module processing is known.
However, unfortunately, its impossible for Trax to know what other synthor modules are being processed on a particular core.
this means, some cores could be unduly overloaded.. similarly SYNTHOR does not know how loaded a core is, due to Trax usage.

in general this is not an issue, as Synthor will try to balance module load across cores, and similarly if you ensure Trax load is balance (using multiple trax), it should 'balance out'.
however, not all Synthor modules are equal, which could adversely affect Trax tracks.

### SSP 
I originally designed Trax for the XMX, simply because the form factor is quite constrained with not as many buttons, smalller displayed compared to the SSP.
so it was better to design for the limited form factor, as its easy to add more for the SSP later.
however, I did alot of testing for Trax and the new mini ui for modules on the SSP, so I ensured compatiblity.

Currently, the SSP is still using that 'compatible' form, as Ive not got around to extending in.
In the future, I hope to free up the UI a bit, make use of more buttons (so less combos), and also to extend to the full IO of the SSP.
mostly, this is a UI tweak, as the underlying core of Trax is flexible on things like numbe of tracks, IO etc, is just constrained by the UI space for the XMX.



## Change Log
* 1.0.0
