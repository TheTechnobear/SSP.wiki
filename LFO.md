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

|Name | Desc|
|---|---|---|
|Pitch|Pitch in v/oct, 0 = C5|
|Freq|Frequency as hz|
|Amp|Attenuation/amplification of signal|
|Phase|Start point of cycle|
|Sync|Synchonize LFO with primary tempo|

## Outputs
|Name | Desc |
|---|---|---|
|Sn1-4|Sine wave |
|Sw1-4|Sawtooth wave |
|Sq1-4|Square wave |
|Tr1-4|Triangle wave |
|-Sn1-4|Sine wave, inverted |
|-Sw1-4|Sawtooth wave, inverted |
|-Sq1-4|Square wave, inverted |
|-Tr1-4|Triangle wave, inverted |

## Notes
Waveforms are NOT bandlimited this means they may alias at high frequencies.
you can use a filter to help here... or use PLTS which has bandlimited waveforms.
