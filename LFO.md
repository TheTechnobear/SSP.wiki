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
|Pitch|Pitch in v/oct| 0v = C5 , -5v = 8.2Hz, +5v = 8.39kHz|
|Freq|Frequency as hz|
|Amp|Attenuation/amplification of signal|
|Phase|Start point of cycle|
|Sync|Synchonize LFO with primary tempo|

## Outputs
|Name | Desc| Scale via Pitch|
|---|---|---|
|Sn[1-24]|Sine wave |8.2Hz - 8.39kHz|
|Sw[1-24]|Sawtooth wave |8.2Hz - 8.39kHz|
|Sq[1-24]|Square wave |8.2Hz - 8.39kHz|
|Tr[1-24]|Triangle wave |8.2Hz - 8.39kHz|
|-Sn[1-24]|Sine wave, inverted |8.2Hz - 8.39kHz|
|-Sw[1-24]|Sawtooth wave, inverted |8.2Hz - 8.39kHz|
|-Sq[1-24]|Square wave, inverted |8.2Hz - 8.39kHz|
|-Tr[1-24]|Triangle wave, inverted |8.2Hz - 8.39kHz|

## Notes
Waveforms are NOT bandlimited this means they may alias at high frequencies.
you can use a filter to help here... or use PLTS which has bandlimited waveforms.



output of square wave directly from SSP.
[[images/squarewave.png]]


