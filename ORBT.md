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

Azimuth is the horizonal **angle**, and is normalised -1 to 1, for 360 deg, this means a phasor/ramp will drive an orbit.

Altitude is elevation angle, and is normalised -1 to 1 , representing +-90 degrees.

Radius is 0 to 1, distance from centre.

The visualisation shows the X/Y placement, and the elevation (Z)

Parameters are fixed offsets to the CV input.

## Tips
X/Y only - if you only want to pan around one plane, leave Altitude as zero, and no CV input (0.0)

Azimuth is NOT bound to -1 to 1, it wll actually wrap around, so if you go 1 -> 1.1, this naturally pans from 1 -> -0.9 !
why? 2 reasons (tips?)
- Azimuth Param + Azimuth CV, you can use have Azimuth parameter set to (e.g) 0.5, use a ramp as CV, and not have to worry about it going to 1.25 !
- Summing Azimuth CV, you can have your normal ramp to drive an orbit, and then add (CV sum) a slower ramp which'll will speed up/slow down the rotation.



Rotation direction ?
ramp vs saw are same shape, just rise n' fall in opposite direction - this in turn means the orbit rotation is opposite :)
Ramp/Phasor = clockwise, saw = anti clockwise

How to dynamically reverse? 
as above, you just need to invert phasor i.e multiply by -1 (or 1).
what does that? - a VCA... use a linear vca, and one that allows -ve cv input
what's nice about a VCA, is if you drive the cv input with a bipolar signal e.g. Tri/Sine wave, you can get it to reverse direction gradually.
... you'd not want it do JUMP clockwise to anti-clockwise

Azimuth and phasors - why?
I'll often talk about phasors (commonly ramp/saw) driving azimuth - why?
simply because a common use-case is rotation, to rotation we need a wave to go -1 to 0 to 1 to -1 .. a ramp , a phasor :)
but thats only one use case... whats its important here is that we are think about phase as time, and so manipulating phasors means you are manipulating time :)

this means, messing with phasor shape, or summing or multiplying them, you can get a lot of different effects.
again, this ges back to point above , about Azimuth not being 'bounded', it gives you the freedom to play, without worrying about getting back to -1 to 1!


you can use DATA A/B and C/D mode to visual spatial movement.
combined with the above, about messing with phasors, using these modes can really help you explore what is happening visually./


Altitude - why not circular (360, rather 180)?
mathematically, its nice to have it 360 deg, as then z plane mimics x/y
however, if you push altitude angle above (e.g) 90 deg over your head, essentially you reverse azimuth directon, I call it azimuth inverstion.
this is really counter-intuitive to use, and actually not useful at all.
But that means phasors don't as expected - true, this is the 'mathematical' convenience I mentioned.
so instead, what you would use is a triangle or sine wave.



although VECT is 2d dimension, Z can still be interesting as a modulation source, e.g. used cutoff modulation to change brightness thru elevation.

the output is describting a sphere... so if you modulate Z, you are also changing the X/Y component.


by using parameters as offset you can create phase relationships across multiple ORBTs

## Change Log
* 1.0.0 Initial Release 
