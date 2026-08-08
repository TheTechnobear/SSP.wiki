# vect - vector panner

move a signal into a cartisian space.

## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/VECT](https://github.com/TheTechnobear/SSP/wiki/VECT)


## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear


## Parameters
|Name | Desc|
|---|---|
|X|offset on X plane|
|Y|offset on Y plane|
|N OUT|Number of outputs|
|Offset|offset from centre of first output|
|Pan Law|Pan law for output, DC = no pan law, 3db = equal power pan|

## Inputs

|Name | Desc|
|---|---|
|Sig|Signal to place|
|X|X coordinate|
|Y|Y coordinate|


## Outputs
|Name | Desc|
|---|---|
|OUT 1-8|outputs 1..N based on N OUT|

## Buttons
|Name | Desc|
|---|---|


## General Usage 
This module will place the incoming signal into a 2d space, where the centre is the listener at 0,0.
X/Y run from -1 to 1, where 0 is centre = listener.

N outputs (aka speakers) are evenly distributed.
Offset is used to offset the first output from 'straight ahead', its is the ratio of the distance between 2 speakers.
Pan Law is DC or 3db - 3db is used to ensure **audio** signals are perceived as not changing volume as they are panned, use DC to pan other CV signals where this is not a requirement.

Parameters are fixed offsets to the CV input.

Visualisation, the right hand side shows speaker placement, and the relative loudness of each. 
The blue dot represents the current x/y placement of the signal.

## Tips

This module was designed alongside ORBT to allow for radial modulation.

joys is also a fun module to use with VECT, as you use it to either move sound directly arond a space, or as an offset.

X/Y parameters offset the incoming signal,  it does not move the listener... though excluding pan law its similar.

using N OUT = 2, gives you a simple stereo panner.

Offset, to understand consider a quad setup, if offset was 0, then the speaker would be directly in front of you.
however, often you'd use diagnonals, to achieve this we use 0.5, i.e. its offset by half the distance between 2 speakers.
the default, 0.5 is therefore common for many speaker configurations, but on higher numbers you may move to 0.

X/Y are clipped.

Visualisation: the outputs displayed are like vumeters, based on RMS, and so have natural 'lag'
at fast modulation rates, they will look like they lagging, this is normal/intended, view it as movement.
at slower (normal audio panning) they will give a good estimation of relative loudness.


## Change Log
* 1.0.0 Initial Release 
