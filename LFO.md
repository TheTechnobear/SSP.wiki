# Overview
Oscillator (both LFO and Audio rate)

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/LFO](https://github.com/TheTechnobear/SSP/wiki/LFO)
* Forum - [https://forum.percussa.com/t/lfo-module](https://forum.percussa.com/t/lfo-module)

## Parameters
|Name | Desc|
|---|---|
|Coarse|Coarse frequency|
|Fine|Fine frequency|
|Ratio|?|
|Detune|Detune frequency|

## Inputs

|Name | Desc| Scale|
|---|---|---|
|Pitch|Pitch in volts|-5v = 8.2Hz, +5v = 8.39kHz|
|Freq|Frequency as hz|
|Amp|Attenuation/amplification of signal|
|Phase|Start point of cycle|
|Sync|Synchonize LFO with primary tempo|

## Outputs
|Name | Desc| Scale|
|---|---|---|
|Sn[1-24]|Sine wave |8.2Hz - 8.39kHz|
|Sw[1-24]|Sawtooth wave |8.2Hz - 8.39kHz|
|Sq[1-24]|Square wave |8.2Hz - 8.39kHz|
|Tr[1-24]|Triangle wave |8.2Hz - 8.39kHz|
|-Sn[1-24]|Sine wave, inverted |8.2Hz - 8.39kHz|
|-Sw[1-24]|Sawtooth wave, inverted |8.2Hz - 8.39kHz|
|-Sq[1-24]|Square wave, inverted |8.2Hz - 8.39kHz|
|-Tr[1-24]|Triangle wave, inverted |8.2Hz - 8.39kHz|

## Square wave
[[images/squarewave.png]]

TB Note: I believe this image is misleading..
I need to double check but I thought the LFOs wave are NOT bandwidth limited (as is shown in this picture) , rather they are idealised/mathematical waveforms.
this is why the are more suited to LFO that audio rate, since they will alias at higher frequencies.
(if you remove this, then you can remove this comment too ;) ) 

