# Overview 
Arpeggiator

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/ARP](https://github.com/TheTechnobear/SSP/wiki/ARP)
* Forum - [https://forum.percussa.com/t/arp-module](https://forum.percussa.com/t/arp-module)

## Parameters
|Name | Desc|
|---|---|
| Step| This is the value that the arpeggiator adds to the input signal each time it advances a “step”|
| Len| Length of arpeggiator e.g. num notes|
| Ratio| Clock division / multiplication factor |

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
| CI | Clock Multiplier Out |


## Notes

Ive not used this much...
generally the idea is send in a pitch, and gate (rst gate).
then you get a new pitch and gate output.

length is the number of notes

Step: Can be both positive for a climbing arpeggio or negative for a falling arpeggio. The output of the arpeggiator will wrap around, which means that if the arpeggio is long enough to “clip” the signal it will wrap around and show up at the bottom of the signal.

step/ratio , 
I think once controls the pitch increase each time
perhaps the other is length of gate output.

CI: the divided/multiplied clock created using the clock input, internally in the arpeggiator.
[ARP Module](https://forum.percussa.com/t/update-30092018-new-arpeggiator-module-with-clock-multiplier-new-sample-browser/483)
