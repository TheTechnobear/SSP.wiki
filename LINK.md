# link - ableton link interface

drives clocks etc via ableton link (wifi)


## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/LINK](https://github.com/TheTechnobear/SSP/wiki/LINK


## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear


## Parameters
|Name | Desc|
|---|---|
|beat|number of beats (see bar)|
|bar|sub division of measure(bar), so defines length of a ‘beat’|
|phase|subdivisions of the link phasor|

## Inputs

|Name | Desc|
|---|---|

## Outputs
|Name | Desc|
|---|---|
|Beat|trig on beat|
|Bar|trig on bar|
|Phase|division of link phasor|
|Playing|is transport started|



## Buttons
|Name | Desc|
|---|---|


## General Usage 

Synchronise with other Ableton link compatible devices over a network connecton, see tips to setup and requirements.

the most common use is to output a beat and bar trig, which are interpreted as time signature e.g. 4/4.
you can then use something like CLKD to create further sub-divsions.

alternatively, you can use the phasor, where link has the phasor as continuous for a phrase/bar.

Limitation :  this is currently a receiver only, rather than peer to peer.

## Tips

Networking see my guide [here](https://github.com/TheTechnobear/SSP/wiki/Networking)

Phasors are fun to manipulate, to play with time ;) 

This module is a little 'confused' in its goal, 
trying to preset both the 'ableton link' viewpoint (phasors), alongside a more musical viewpoint.
for various reasons these two dont really fit together, so this module may be divided into two modules to make this a bit clearer.
this I discussed on the Percussa forum [here](https://forum.percussa.com/t/wifi-capabilities-to-get-abelton-link/2002/4)


## Change Log
* 1.0.0 Initial Release 
