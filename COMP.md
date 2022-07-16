# comp - stereo compressor

simple stereo compressor with sidechain input

**currently this is available as Early Access via ko-fi** 


## Documentation
Note: This is the primary page for documentation on this modules
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/COMP](https://github.com/TheTechnobear/SSP/wiki/COMP)
* Forum - [https://forum.percussa.com/t/comp-by-thetechnobear](https://forum.percussa.com/t/comp-by-thetechnobear)


## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear


## Parameters
|Name | Desc|
|---|---|
|Ratio| ratio of compression| 
|Threshold| threshold where compression starts| 
|Attack| attack of the compression|
|Release| release of the compression|
|Makeup| amount of makeup gain|

## Inputs
|Name | Desc|
|---|---|
|In L| audio input for left|
|In R| audio input for right, normalled to left|
|Sidechain| sidechain input|

## Outputs
|Name | Desc|
|---|---|
|Out L | left output|
|Out R | right output|



## Buttons
|Name | Desc|
|---|---|
|AutoM|Auto makeup|

## General Usage 

Compressors are used to compress signals into a certain amplitude range.
without a sidechain input, it simply applys the makeup gain.
with a sidechain input, the compressors looks for the signal exceeding a theshold, and when it does it will compress the audio input signal.
how fast it does this and how quickly it stops doing this, is controlled by attack and release.
how much is controlled by the makeup gain and ratio.

auto makeup, looks at the signal level and determines how much gain/reduction to apply.


typical use ( in some musical genres ) :
use a bass drum input on the sidechain input, to compress the signal of other musical parts.
typically something like a melodic line e.g. pad



## Tips
the left and right input/output are independent, so you can use for completely separate mono signals, they wont be mixed.
of course, they will share parameters and sidechain input.


## Change Log
* 1.0.1 early access release


