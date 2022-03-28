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
|LFO signal|Sine, Sawtooth, Square, Triangle (inverted, non-inverted) |8.2Hz - 8.39kHz|
