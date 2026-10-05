# Orca - Hundred Rabbit's Orca

## What is it?

Hundred Rabbit's description
Orca is an esoteric programming language and live editor designed to quickly create procedural sequencers. Every letter of the alphabet is an operation, lowercase letters execute on *bang*, and uppercase letters execute each frame.

you can find find lots of details on how to use etc 

https://wiki.xxiivv.com/site/orca.html

note: this is a port of Orca-C, so some info is here too:

https://github.com/hundredrabbits/Orca-c/blob/master/README.md


## Status
Experimntal :) 

## Dependancy / Install
this is dependend on TB Apps, you will NEED to have [[PercCmd|PercCmd]] to use it.

Eventually this will become part of TBApps so shipped with that ready to go,
but whilst I play / work on it, its going to be separate.

#### Download
0. Pre-requiste
you must have installed TBApps already, because we need the PercCmd launcher

1. Download the relevant version
[Orca SSP](https://www.dropbox.com/scl/fi/vrpex8l6ayonfan5atqoz/orca_ssp.zip?rlkey=690o3r7fh45euhppnqvignzcg&st=pcp7jout&dl=0)
[Orca XMX](https://www.dropbox.com/scl/fi/au37v4j1u16k3p7jppfl3/orca_xmx.zip?rlkey=8d8g2n7gg2xckhg94908gqj07&st=erunctos&dl=0)


3. Mount the SD card from your SSP / XMX on your computer

4. (optional/recommended) copy the perccmd.json from sdcard to your computer
this is just a backup, in case for some reason the new perccmd.json was broken, then this could be used to get back to where you were.

5. Unzip the zip file on your computer
copy as is to the sd-card, so perccmd.json will be overwritten, and you have a new 'orca' directory.

6. Unmount sdcard, put back in SSP/XMX 
then see below for how to run.


## Updating
after initial install you can simply replace orca/orca if its a small update

## Running Orca
Plun in a computer keyboard to your SSP/XMX... no use without this.

When you power on the SSP/XMX. hold button 4  - see PercCmd for more details.
remember: you can go back to Synthor, but hold button 1 on power up.

from there, see the orca guide at :

https://github.com/hundredrabbits/Orca-c/blob/master/README.md


## Limitations
This is currently just a straight port of the terminal app, you need a computer keyboard to use.

it does not *currently** support the SSP/XMX encoders/buttons, this is partly because Im wondering how useful that would be.


### Files
everything lives in the orca subdirectory of /media/BOOT i.e. your SD card root

to uninstall, simply delete this directory... and revert to your old perccmd.json.
that said, this take virtually no space, and will not impact anything else, as its a standalone app.


## History
I actually had this running a LONG time ago on my SSP.
but I could not make public because I didn't have a 'launcher', I used the command line to launch, not very friendly for end-users ;) 
But perccmd changed that, I now have a way to launch arbitary apps - which opens a lot of possiblities


## The future ?
Many ideas... 
some obvious ones would be.
- CV IO
- hardware support
- Graphical inteface?

these are not trivial, as Orca is not an 'audio app'.
what I'd really be doing is ditching the UI and alot of other code, and using it as a 'starting point' for a completely new app.
so here we are testing the waters a bit, is anyone even interested ;) 

if that was done, then potentially this could also later become a Synthor module, 
though how useful that is, really depends if we can think about how to make this work for CV! 

