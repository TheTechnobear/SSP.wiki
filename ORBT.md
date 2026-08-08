# orbt - orbit

polar to cartesian converter

## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/ORBT](https://github.com/TheTechnobear/SSP/wiki/ORBT)


## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear


## Parameters
|Name | Desc|
|---|---|
|Azimuth|Angle on a horizontal plane|
|Altitude|Elevation angle|
|Radius|Radius, distance from centre|

## Inputs

|Name | Desc|
|---|---|
|Azimuth|Angle on a horizontal plane|
|Altitude|Elevation angle|
|Radius|Radius, distance from centre|

## Outputs
|Name | Desc|
|---|---|
|X|X / Horizontal X axis|
|Y|Y / Horizontal Y axis|
|Z|Z / Vertical axis|

## Buttons
|Name | Desc|
|---|---|


## General Usage 
This module is designed to convert from a polar / angular system to a cartisian system aka x/y/z.
Alongside the Vector panner (VECT), it can be used to create orbits or other polar modulations.

Azimuth is the horizonal angle, and is normalised -1 to 1, for 360 deg, this means a phasor/ramp will drive an orbit.

Altitude is elevation angle, and is normalised -1 to 1 , representing +-90 degrees.
The 180 deg of elvevation is to prevent azimuth inversion.

Radius is 0 to 1, distance from centre.

The visualisation shows the X/Y placement, and the elevation (Z)

Parameters are fixed offsets to the CV input.

## Tips
X/Y only - if you only want to pan around one plane, leave Altitude as zero, and no CV input (0.0)

although VECT is 2d dimension, Z can still be interesting as a modulation source, e.g. used cutoff modulation to change brightness thru elevation.

the output is describting a sphere... so if you modulate Z, you are also changing the X/Y component.

you can use DATA A/B and C/D mode to visual spatial movement.

by using parameters as offset you can create phase relationships across multiple ORBTs

## Change Log
* 1.0.0 Initial Release 
