# mtmo midi tools - midi monitor

a simple midi monitor, displaying note, cc, aftertouch, channel pressure, clock


## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/MTMO](https://github.com/TheTechnobear/SSP/wiki/MTMO)
* Forum - [https://forum.percussa.com/t/midi-tools-modules-by-thetechnobear](https://forum.percussa.com/t/midi-tools-modules-by-thetechnobear)


## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear


## Parameters
none
## Inputs
none

## Outputs
none


## General Usage 

a simple midi monitor, displaying note, cc, aftertouch, channel pressure

the clock indicator is ON, if the module detects clock messages

the midi input device and channel is select in the system view (Left Shift+Right Shift)

## Tips


## Limitations 
changing presets : 
the current SSP firmware, has a bug where it connects to the 'internal midi' device that is created when this module opens a midi device, this causes SSP to crash if you change presets.
workaround: before switching presets, reconnect a physical midi device to the SSP or delete this module from the patch.
fix: this is fixed in the next SSP firmware updated (currently not released) 


## Change Log
* 2.0.0 release for new ssp image
* 1.0.1 release
* 1.0.0 early access release


