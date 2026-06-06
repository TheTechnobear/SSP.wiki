# TraxHost - a percussa plugin host.


## Dependancy / Install
this is now installed via the TB Apps, you will NEED to have [[PercCmd|PercCmd]] to use it.

## Updating
after initial install you can simply replace TraxHost if its a small update

## History and Why?

When I was creating Trax, I wanted to create a standalone applicaton for the XMX, 
a more 'limited' virutal modular with more of a focus on performance.

however, at the time, we didnt have the XMX harware yet....
so I decided to start development of Trax as a plugin within Synthor...

then when the hardware became available, Id have a super lightweight host, to create it 'standalone'

and that is how TraxHost was born....


## Plugin Host - whats it do?

Is i limited to Trax?
Nope... it is just a 'host', it doesn't have any real link to Trax at all...

as above, is a lightweight host that just loads a plugin and then connects the hardware inputs and outputs to plugins inputs and outputs.
That's it :) 


This means it can actually host ANY percussa plugin.

e.g. 
want to run CLDS as a standalone app ?
its simply `TraxHost plugins/clds`, 
see [[PercCmd|PercCmd]] for how you can make this work as a boot opton.


note: ok, there are some additional 'complications' e.g. it handles calibration.


## Limitations
It's lightweight ... so had NO UI of its own!


So, I wanted to the plugin to have FULL control over the hardware. to make no assumptions about what it wanted to do or control
this was super important for Trax and the XMX, there were no 'buttons spare' to start having a UI within TraxHost.

eg. 
I could not say one of the (synthor) menu buttons would being up a menu to do 'host functions', 
there is just simpy not enough gestures to allow this on the XMX.


### implications - state
SO... thats the main 'missing' feature in TraxHost, if a plugin wants to save/restore state, it must do it from within the plugin.
note: like Trax, a plugin can support both host save/restore and its own mechanis,

what does this mean?
well, if we use CLDS as an example
the plugin will work fine, IO is mapped to CLDS 


### implications - IO mapping and scaling
any other limitations?
since there is no host UI, TraxHost cannot show you what the hardware ports are linked to which plugin ports, nor allow any kind of scaling.
again, because the plugin has full control, so is unlikely (unless designed, like Trax) to have this functonality.


### USB audio interace
ok, XMX does not have this enabled yet...
on the SSP this functionality is spread about a bit, partly configFS, usb gadget, alsa and synthor.

TraxHost uses alsa, so in theory could use the USB audio interface 
BUT....
Synthor does the intialisation of configfs/usb gadget, to make it available to alsa.

so I need to replicate that in TraxHost, Ive done some experiments in this area, but its not complete/finalised.
hopefully, one day, I'll merge physical IO and USB audio IO in the same way as synthor.



## The future - PercHost ?
TraxHost is good for what its designed for, which is primarily a way of running 'full featured' plugins as standalone apps.
These plugins are likely designed with this usage in mind! 

Could it be made more functional? overcome the limitations?

Yes, this is an idea I have on my ideas board for a while...

it would be relatively simple, to have a command line flag, that allow 2 modes of operation.
a) raw mode - the existing mode, plugin has full control.
b) host mode - an extended mode with a UI 

note: if this happens , I will rename to PercHost, to drop the Trax association.

in host mode, I'll assume the plugin is more constrained, and I will have a 'button gesture' that will bring up a UI for TraxHost.
this could include - plugin IO mapping and scaling, state load and restore.

I'd probably keep this still quite limited... really just focus on, allowing a user to use a particular plugins as if it were a 'real eurorack model', 
just retaining for each run, and the IO mapping to compensate for plugin IO ordering may not be as you want for hardware.

why not change plugin? mutiple plugins? (insert you idea here ;)) 

well perhaps, I might go further, but the question is why? 
the more 'feature rich' I add to TraxHost, the more it just becomes Synthor / Trax.

in particular, many of these features are already in Trax...
and it does get complicated fast... e.g. multiple plugins, means more cores... etc etc, all things solved already in Trax/Synthor.


so yeah, PercHost would likely stay light, think of it turning the XMX/SSP into a single eurorack module (from an existing plugin).
you want more flexibility, look at Trax/Synthor



