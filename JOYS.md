# joys - joystick interface

interface to generic hid compliant controllers.

## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/JOYS](https://github.com/TheTechnobear/SSP/wiki/JOYS)


## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear


## Parameters
|Name | Desc|
|---|---|
|Device|Device name|
|S1-24|controller axis/buttons|

## Inputs

|Name | Desc|
|---|---|

## Outputs
|Name | Desc|
|---|---|
|OUT 1-24|outputs 1..24|

## Buttons
|Name | Desc|
|---|---|
|Refresh|Rfresh device list|


## General Usage 
Axis and buttons are selected in Slots 1 to 24, and are output on out 1 to 24.
you can see in the parameters the output as you move the controller.

This is using a raw low level generic interface, and so axis and button names are not known,
also there are axis and buttons reported that do not acutally correlate to controller inputs.
the user can create a preset file ( a json file to store in ./js-presets), that details :
- which axis and buttons to use, 
- names for these axis buttons
- scale / offset and inversion.

an example for the PS5 dualsense can be found [here](https://github.com/TheTechnobear/SSP/wiki/ps5-dualsense.json), 
place this in a folder called js-presets on the sdcard, and it will be picked up.

when a preset is not found for a controller, you will simply see axis as A:number B:number.
try each with your controller to determine mapping, and if the input needs scaling.
you can use that number (aka event code) to create this preset, and scaling info to create the preset.


## Tips
Compatibility is **highly** dependent on hardware, and if it is recognised by the SSP/XMX.
Controllers that require specialised drivers are unlikely to work.


preset: 
if you see an axis input as being unipolar (0..1) (common), and you want it to be bi-polar,
use a scale of 2.0 and offset of -1.0.
presets are useful as they also eliminate all the axis/buttons that are not really used.


Controllers tested:
- PS5 Dualsense - working, preset file available [here](https://github.com/TheTechnobear/SSP/wiki/ps5-dualsense.json)
- PS4 Dualshock - working 
- PS3 Dualshock - does not work (needs driver support)
- Xbox (one?) - does not work, older may work.
- Other generic controllers, have worked for me.

known issue:
I've have seen occasions where a 'working' controller does not get recognised, refresh + disconnecting can work.
Sometimes (related?) after hitting refresh it can take a few second to become available. 
Its unclear if this is a low lever driver issue or is something that I can resolve.

the XMX does not currently seem to recognise controllers, Im still investigating this.
this may or may not be resolved at at later date.

## Change Log
* 1.0.0 Initial Release 
