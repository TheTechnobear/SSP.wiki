# Overview 
stereo granular oscillator , include live recording

## Documentation
* Wiki - [https://github.com/TheTechnobear/SSP/wiki/GRA](https://github.com/TheTechnobear/SSP/wiki/GRA)
* Forum - [https://forum.percussa.com/t/granular-module](https://forum.percussa.com/t/granular-module)
* Forum - [https://forum.percussa.com/t/update-12032019-new-recorder-phase-distortion-fx-parameters-live-granular-lfo-wto-env-updates-macro-module-preset-collection-bugfixes-walkthrough-video/567](https://forum.percussa.com/t/update-12032019-new-recorder-phase-distortion-fx-parameters-live-granular-lfo-wto-env-updates-macro-module-preset-collection-bugfixes-walkthrough-video/567)


# Parameters
|Name | Desc|
|---|---|
| Sel | Select wave to load into buffer, with Load|
| Start| Playback start position|
| Len| Length of sample playback|
| Level| Amplitude of playback|
| GrCo| Grain coarse frequency|
| GrFi| Grain fine frequency|
| GrDur| Grain Duration |
| NrGr| Max number of grains|
| Tune | fine tune frequency of sample ?|
| Crse| coarse frequency of sample|
| Fine| fine tune frequency of sample|
| Rand| Random pitch of grains| 
| Dub | Overdub recording ?|
| Blend | Mix in and granular signal| 
| Pan | Stereo Pan of grains| 
| PRand | Randomise Pan| 
| Text | Texture, window used for grains| 


## Inputs
|Name | Desc|
|---|---|
| Pitch| Playback pitch in v/oct|
| Start| Playback start position|
| Len| Length of sample playback|
| Freq| Playback frequency in Hz|
| Amp| Amplitude of playback|
| In1-2| Input signal, L/R| 
| RGate| Record gate|
| GrF| Grain frequency|
| GrDur| Grain Duration |
| NrGr| Max number of grains|
| Rand| Random pitch of grains| 
| Dub | Overdub|
| Blend | Window| 
| Pan | Stereo Pan of grains| 
| PRand | Randomise Pan| 
| Text | Texture, window used for grains| 
| Trig | Trigger grain| 


## Outputs

|Name | Desc|
|---|---|
| Out1-2| Output signals L/R|

## Buttons
|Name | Desc|
|---|---|
| Load | load sample into buffer|
| Clear | clear buffer|
| Live | enable live recording on input |
| Rec | Record input|
| Ldw | Load sample as window|
| Clw | Clear window sample|
| SvW | Save window sample|


# Notes


# Tips 
- Using [NrGr/GrDur effectively](https://forum.percussa.com/t/granular-crashes-each-use/819/19)

# More intel

ability to load your own windows from WAV files
ability to save standard windows as a WAV file for editing/creating your own windows
added extra modulation inputs for new settings/features including window selection and manual trigger input
added code to support live input recording and looping with overdubbing, dry/wet mix, overdubbing amount, and toggles to start/stop recording and enable/disable live input.
added 8 grain windows with manual selection and modulation target with morphing. Windows include Rectangular, Triangular, Hann, Hamming, Blackman, Blackman-Harris, FlatTop and Sine.
auto-resizing code for GUI components
added code to draw granular window while being modulated
new pan randomization parameter/code while supporting manual pan setting as well
new code to support both mono and stereo input depending on how many signals are patched. Also support for stereo output of course.
speed up granular drawing code

Current list of granular modulation inputs:
|Name | Desc|
|---|---|
| Pitch | pitch of grains|
| Start | start of grain selection window|
| Len | length of grain selection window|
| Freq | freq modulation input|
| Amp | amplitude modulation input f|
| In1 | live signal left input|
| RGate | gate input for start/stop recording|
| GrF | grain trigger frequency|
| GrDur | grain duration|
| NrGr | max number of grains allowed|
| Rand | randomization of grain duration/pitch|
| Dub | overdubbing factor for live input|
| Blend | dry/wet mix between live input and granular output|
| Pan | panning control for grains|
| In2 | live signal right input|
| PanRand | randomization of pan position of grains|
| Text | input for modulating grain window selection|
| Trig | manual trigger input for grains|

Current list of granular parameters:

Select - file selection
Start - start of selection window for grain selection
Length - length of selection window
Level - level of grains

GrCoarse - grain trigger coarse freq
GrFine - grain trigger fine freq
GrainDur - duration of grains in ms
NrGrains - number of grains allowed

Tune - tuning of grains
Coarse - manual coarse pitch (frequency) setting of grains
Fine - manual fine pitch (frequency) setting
Random - amount of randomization of grain duration and pitch

Dub - overdubbing factor for live input, determines mix of previous signal in buffer with new signal
Blend - dry/wet mix between live input and granular output
Pan - manual pan setting for grains
PanRand - randomization factor for panning of grains
Text - grain window selection


