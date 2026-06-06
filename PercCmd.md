# PercCmd - a bootloader for the SSP and XMX

By default the percussa hardware always boots into their virtual modular [[Synthor|Synthor]].
This provides a simple, out of the box solution for end users.

Synthor is great, because it allows 3rd party developers can create thier own plugins, and so extend whats possible with it.
e.g. new oscillators, more fx etc.


But what if you want more?

The XMX/SSP are powerful hardware devices that run (an optimised version of) Linux.
This means developer can create thier own linux applications that completely take over the hardware, 
and do whatever they want, going beyond the Synthor experience.

Its also possible to port other software thats written for other devices.

for the developer, they can simply connect into the SSP / XMX via a network connection, 
and stop Synthor, and start thier application.

But what about end users?

Wouldn't it be nice, if when the SSP/XMX boots up , you could select an app to run?

That's what PercCmd is! 


# Installation 
please refer to the installation guide included in TB Apps zip file

# Upgrade
after initial install, you can update PercCmd

# How to use?

on the SSP and XMX there are is a 2 x 4 grid of buttons.
next to encoders on SSP, above encoders on XMX.


theres are numbered by convention as follows

button layout: 
-----------------
| 1 | 2 | 3 | 4 |
|---|---|---|---|
| 5 | 6 | 7 | 8 |
-----------------


When you powercycle the SSP/XMX, 
If you are 
- holding a one of these buttons will launch different applications.
- NOT holding a button, it will launch the last app you launched.

currently the following aps are configurd:
1 : [[Synthor|Synthor]]
2 : [[TraxHost|TraxHost]] with Trax plugin
3 : [[ER-301|ER-301]] 

users or devs can add or change this list, more details below


note: be patient when launching apps... linux can take about 30 seconds to start.

# Failsafe

what happens if you misconfigure? or press a button without a configuration?

PercCmd attempts to failsafe to launching `/media/BOOT/SYNTHOR` whenever it encouters issues.

Exception: the app you try to launch, continuously fails.
One of the roles of PercCmd is to relaunch apps if they fail, e.g. a bad module code within Synthor.
so if the app has a bug it will continue to relaunch it, you often can hold a button to launch someting else.

# It's not working - help!
ok, I don't really know any scenarios this happens, usually, if you powercycle and hold a button, you can alwayss go back to e.g. Synthor.

BUT if for some reason that fails you can 
- delete `/media/BOOT/lastBtn`, this will make it launch first configured app
- rename `/meda/BOOT/perccmd.json`, it PercCmd is missing its configuration file, it should just launch synthor, see above.


# Do I really have to hold the button down for the whole time its booting?
no, not really...
you only have to be holding, when PercCmd starts, which is quite late into the boot process.
the issue is, you dont know when that is , but you can start to feel it after a while ;)


# Why no UI / Menu?
As mentioned above, a secondary role PercCmd has is to ensure apps restart if they fails.
this means, it needs to stay resident in memory.
(this also potentially opens up other possibilities in the future)

I was keen that it was 'super lightweight', taking no cpu nor ram from the running apps.
Adding a UI, means accessing the framebuffer, having drawing code and fonts, all would mean more memory usage.

I **may** review this in the future, but I do believe the compromise in usability is worthwhile.


# Configuring - perccmd.json
So , PercCmd is a utility, its not bound to my apps, not any particular use.
you could configure it to do what even you want

This is all done using a JSON file, called perccmd.json.

lets take a look at it.. 
```json
{
	"commands":
	[
		{
			"command": "./Synthor",
			"directory": "/media/BOOT"
		},
		{
			"command": "./TraxHost",
			"directory": "/media/BOOT",
			"args" : "plugins/trax"
		},
		{
			"command": "./er301.elf",
			"directory": "/media/BOOT/er301"
		}
	]
}
```

## a bit of info on JSON

ok, this is not a deep dive into the JSON file format, you can find guides on this only.
Main parts to see are, its based around name / value pairs, separated by a colon, and Im only using strings here.
The  `{` `}`, a group/object, make up of other element. as a comma separated list.
The  `[` `]`, are lists of items, again comma separated.

Note: the most common error, is the LAST element in a collection or list does NOT have a comma!
take a look about and see where commas are and are not!

Note: list vs group?  lists are a set of items that are 'the same' e.g. the commands list, is a list of objects.

there are many editors, both online and offline that you can use that will 'syntax check' JSON files.
this is recommended for beginners.


## What does this mean?
But, anyway, Don't worry, too much, just follow the pattern ;) 

well we can see, there are 3 commands in the list, we can have up to 8 in this list, more will be ignored

each has 
command : the executable that will be launched
directory: the working directory. 
args: command line arguments (optional)

note: executable, will by default be looked for in the working directory.

so we can see, TraxHost is run in `/media/BOOT` with the Trax plugin. (TraxHost uses plugin name without .so)

comma alert ! 
see how the directory element on TraxHost has a comma aftert it, unlike others.
thats because args is now the end of the list.
also, notice how that comma for list is scoped to the `{ }` and `[ ]`, they are different 



## Let's add another one, and see what changes!

```json
{
	"commands":
	[
		{
			"command": "./Synthor",
			"directory": "/media/BOOT"
		},
		{
			"command": "./TraxHost",
			"directory": "/media/BOOT",
			"args" : "plugins/trax"
		},
		{
			"command": "./er301.elf",
			"directory": "/media/BOOT/er301"
		},
		{
			"command": "./TraxHost",
			"directory": "/media/BOOT",
			"args" : "plugins/clds"
		}
	]
}
```

ok, so now button 4 will launch CLDS as a standalone app using TraxHost.

now the key thing here to watch for are the commmas! 
notice, you I added one after the '}' for er301, and I don't have one after the new TraxHost block.
that is because the er301 block is now not the end of the list, and the new TraxHost one is.



