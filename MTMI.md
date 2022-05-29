# mtin midi tools - midi input

midi input with selectable source, and v/oct with pitchbend

## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/MTMI](https://github.com/TheTechnobear/SSP/wiki/MTMI)
* Forum - [https://forum.percussa.com/t/midi-tools-modules-by-thetechnobear](https://forum.percussa.com/t/midi-tools-modules-by-thetechnobear)

## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear

## Parameters
|Name | Desc|
|---|---|
|CC A-H|select CC number mapping|
|PB Range|range of pitchbend in semis|

## Inputs
none

## Outputs
|Name | Desc|
|---|---|
|CV A-H|output CC signals|
|V/Oct|pitch output v/oct included pitchbend|
|Vel |velocity output|
|Gate |gate output for note|

## Buttons
|Name | Desc|
|---|---|
|Slew CC|Slew aka smooth CC changes|


## General Usage 

why do we need another midi input object when we have MIDI...

I'm glad you asked ;)

Currently the MIDI module is fixed to using the first midi device connected.

MTIN allows you to assign any connected midi input

Slew CC , this allows the incoming CC (7bit) messages to be slew a bit, useful if you want to use with audio signals.
the midi input device and channel is select in the system view (Left Shift+Right Shift)


## Limitation

changing presets : 
the current SSP firmware, has a bug where it connects to the 'internal midi' device that is created when this module opens a midi device, this causes SSP to crash if you change presets.
workaround: before switching presets, reconnect a physical midi device to the SSP or delete this module from the patch.
fix: this is fixed in the next SSP firmware updated (currently not released) 

generally midi is processed at 'control rate', so once per audio buffer.
however, the processing of midi is external to the audio host, so it is not intended to be 100% precise.
do not expect sample accuracy!

(though slew is done over one buffer)

## Tips

v/oct takes into account pitch bend, using the pitch bend range.
(you can set this to zero if you do not want pitchbends)

since this is MONOPHONIC, note behaviour is legato.

so if you play one note, then play another ..
the pitch will change and gate will go high, new velocity (as expected
you will then get a gate off ONLY when this last note is released
not the first note.



## Change Log
* 2.0.0 release for new ssp image
* 1.0.1 release
* 1.0.0 early access release

