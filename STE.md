# Overview 
Step sequencer with (64) patterns 

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/STE](https://github.com/TheTechnobear/SSP/wiki/STE)
* Forum - [https://forum.percussa.com/t/step-sequencer-module](https://forum.percussa.com/t/step-sequencer-module/201)

## Parameters
|Name | Desc|
|---|---|
| Tem| Tempo|
| DivF| Division factor , for DivIn|
| PLen| pattern length|
| StLen| Step length|
| StLs| Step values size ?|
| P| Select pattern|
| From | start of pattern position? |
| StepV (64)| Step value|

## Inputs
|Name | Desc|
|---|---|
| StLen | Step length|
| Tem | Tempo|
| Clock | Clock input |
| Begin | Reset to begin of pattern|
| End | Reset to end of pattern|
| Pos | Set position within pattern|
| P | Select pattern|
| PLen | pattern length|
| DivF | Division factor , for DivIn|
| From | start of pattern position? |
| Dir | Direction|
| Start | Start sequencer |
| Stop | Stop Sequencer|
| DivIn| Dividable step trig input |



## Outputs

|Name | Desc|
|---|---|
| S1-2 | Step value|
| G1-2| Gate value |
| L1-2| Last value on Gate|
| Clk | Clock output|

## Buttons
|Name | Desc|
|---|---|
| IntClk | use internal clock|
| IntSyn | Sync to other STE|
| Tap| Tap Tempo|
| Reset | reset pattern|
| Begin | reset to start of pattern|
| Copy | copy pattern|
| Paste | paste pattern|
| -PG/+PG | move between steps parameters|
| G1 (64) | toggle gate 1|
| G2 (64) | toggle gate 2|


## Notes
