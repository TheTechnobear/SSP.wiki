# mttr midi tools - midi triggers

use midi notes to create cv trigger with velocity

## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/MTTR](https://github.com/TheTechnobear/SSP/wiki/MTTR)
* Forum - [https://forum.percussa.com/t/midi-tools-modules-by-thetechnobear](https://forum.percussa.com/t/midi-tools-modules-by-thetechnobear)

## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear



## Parameters
|Name | Desc|
|---|---|
|Note A-H|Note for trigger|

## Inputs
none

## Outputs
|Name | Desc|
|---|---|
|Trig A-H|output trigger|
|Vel A-H|velocity output for trigger, from midi|


## General Usage 

## Limitations
changing presets : 
the current SSP firmware, has a bug where it connects to the 'internal midi' device that is created when this module opens a midi device, this causes SSP to crash if you change presets.
workaround: before switching presets, reconnect a physical midi device to the SSP or delete this module from the patch.
fix: this is fixed in the next SSP firmware updated (currently not released) 



## Change Log
* 2.0.0 release for new ssp image
* 1.0.1 release
* 1.0.0 early access release

