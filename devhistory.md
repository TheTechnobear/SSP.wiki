# Development History

this is a short history of the Percussa SSP from a development perspective by TheTechnobear

I think this could be useful for understanding why things are the way they are, and also to frame some information that may be out of date.

note: this is my personal explanation, not an official stance etc.

## the beginnings and linux 
originally, the SSP used a full linux distro, that was 'tuned' for real time use, normal things you might expect if you are used to linux dev for real time / audio use.
later, VST compatibility was added to SYNTHOR (the virtual modular app used by SSP), i.e a VST host ability was added.

## VST era
however,  whilst adding the VST hosting gave devs (like me) the possibility to create modules for the SSP, the VST compatibility was really a red herring.
most VSTs dont support linux, nor did they support ARM, and even if they did, and you could compile for the SSP, without a keyboard / mouse they were pretty much useles..
so I never bother porting anything, I just used it to create my own custom modules.

at which point, it became clear the VST SDK  had various limitations in this use-case, so Percussa moved to a (very simple) proprietary SDK 

## SSP SDK
https://github.com/percussa/ssp-sdk


the SSP SDK, made it very easy to create modules for the SSP, with various advantages over the VST, and a very much simplified interface.
however, what I did to retain some of the benefits (testing on desktop), was create a 'shim' layer, basically, my plugins were still VSTs but also supported the new SSP SDK, and could make use of the additional features it provides.

around this time, SYNTHOR internally stopped using JUCE, which it had used for things lilke VST hosting. (this creates some oddities) 

## Buildroot
the next major change for the SSP, was a move away from using a modified distro, and instead have custom buildroot image instead. 
the main purpose of this was to cut down significantly on the number of background processes etc that are required to run. so freeing up memory. also, it moved to later kernel etc, which also supported opengl, see [here](https://forum.percussa.com/t/exciting-news-software-update-and-superbooth-presence/1511/6)

the important side of this as a developer, is it now means you cannot build on the SSP itself, as it doesn't have all the tools etc, as its 'slimmed down'  (normal for embedded devices)
instead you wlll need to compile against a buildroot image.

I think most of this I covered in [this topic](https://forum.percussa.com/t/creating-modules-for-the-ssp-aka-ssp-sdk-updated/1601) .
the RNBO topic may also be a useful source of information, as I tried to make that more user friendly.



-----

overall, Ive tried to keep the documentation up to date as changes happened, 
but, frankly, often, Ive really been the only developer using this stuff, so its quite possible things are missing, or I've taken certain dependancies for granted. 

(actually, my work on RNBO has meant others have successfully got things working too.. so Im more hopeful it complete now :)) 

as background, for setting up....
its easiest to get a development environment working on a x86_64 linux machine, as that is what Bert uses. though, I personally, use a mac for most of my work.








 