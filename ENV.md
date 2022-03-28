# Overview 
ADSR Envelope

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/ENV](https://github.com/TheTechnobear/SSP/wiki/ENV)
* Forum - [https://forum.percussa.com/t/env-module](https://forum.percussa.com/t/env-module)

## Parameters
|Name | Desc|
|---|---|
| Ack | Attack time for envelope|
| Dcy | decay time for envelope|
| Sus | Sustain time(?) for envelope|
| Rel | release time for envelope|
| SLvl | Sustain level for envelope|
| TA | Attack shape, e.g. curve/linear|
| TDR | Decay/Release shape, e.g. curve/linear|

## Inputs
|Name | Desc|
|---|---|
| Gate | gate to trigger and sustain ADSR|
| Amp | Amplitude of output|
| Attack | Attack time for envelope|
| Decay | decay time for envelope|
| Sustain | Sustain time(?) for envelope|
| Release | release time for envelope|
| SustainLvl | Sustain level for envelope|
| TargetA | Attack shape, e.g. curve/linear|
| TargetDR | Decay/Release shape, e.g. curve/linear|


## Outputs

|Name | Desc|
|---|---|
| Out| Output signal|


## Notes

note sure about sustain, usually sustain would be just a level, since time is dictated by the gate.

