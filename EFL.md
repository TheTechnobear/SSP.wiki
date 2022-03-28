# Overview 
Quad envelope follower

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/EFL](https://github.com/TheTechnobear/SSP/wiki/EFL)
* Forum - [https://forum.percussa.com/t/efl-module](https://forum.percussa.com/t/efl-module)

## Parameters
|Name | Desc|
|---|---|
| Att1-4 | attack for follower|
| Rel1-4| decay for follower |
| Thr1-4| threshold for follower |

## Inputs
|Name | Desc|
|---|---|
| In1-4| input signal|


## Outputs

|Name | Desc|
|---|---|
| E1-4| Envelope output signal|
| G1-4| Gate output signal|



## Notes

the envelope follower will attempt to follow the input signal, and output an envelope that matches.
the gate will be sent when the envelope start/stops.
the parameters affect how quickly the envelope will follow the input signal, tune to according to input signal
