# Overview 
Arpeggiator

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/ARP](https://github.com/TheTechnobear/SSP/wiki/ARP)
* Forum - [https://forum.percussa.com/t/arp-module](https://forum.percussa.com/t/arp-module)

## Parameters
|Name | Desc|
|---|---|
| Step| step size?|
| Len| Length of arpeggiator e.g. num notes|
| Ratio| ?|

## Inputs
|Name | Desc|
|---|---|
| In | pitch input v/oct ?|
| Clk | Clock used for arp|
| Rst Gate | Reset arp|


## Outputs

|Name | Desc|
|---|---|
| Out | pitch output  |
| Gate | gate output  |
| CI | no idea ? |


## Notes

Ive not used this much...
generally the idea is send in a pitch, and gate (rst gate).
then you get a new pitch and gate output.

length is the number of notes

step/ratio , 
I think once controls the pitch increase each time
perhaps the other is length of gate output.

no idea what CI is ;) 
