# Overview 

3D wavetable oscillators

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/WTO](https://github.com/TheTechnobear/SSP/wiki/WTO)
* Forum - [https://forum.percussa.com/t/wavetable-oscillator](https://forum.percussa.com/t/wavetable-oscillator)

## Parameters
|Name | Desc|
|---|---|
| Sel | Used to select wavetable file, select then use LOAD button|
| Crse | Coarse tuning in hz|
| Fine | Fine tuning ih hz|
| NrWav| Number of waves in the wavetable file|
| X | X position in wavetable|
| Y | Y position in wavetable|
| Z | Z position in wavetable|
| NrOsc| Number of oscillators these are slighly detuned?|


## Inputs
|Name | Desc|
|---|---|
|Pitch|pitch in v/oct|
|Freq|frequency in hz|
|Amp| amplitude (gain) of signal|
|Spread|detuning of oscillators , see NrOsc?|
|Sync| sync oscillators?|
| X | X position in wavetable|
| Y | Y position in wavetable|
| Z | Z position in wavetable|


## Outputs

|Name | Desc|
|---|---|
| Out | Output signal |


## Notes

as this is a 3d wavetable the NrWav is taken a cube.
so if you specify 64, when its taken as 4 waves per axis e.g. 4x4x4 