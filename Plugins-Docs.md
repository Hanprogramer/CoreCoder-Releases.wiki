# Welcome!
Welcome! This is the plugins system documentation for Core Coder (since v1.1.0). You can find tutorials, tips, howtos, and other cool things.
[Check out example plugin here](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Basic-Plugins-Example)
* [corecoder:plugins](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderplugins)
### Events / hooks
* [corecoder:buttons](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderbuttons)
* [corecoder:close](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderclose)
* [corecoder:refresh](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderrefresh)
### Methods 
* [corecoder:print](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderprint)
* [corecoder:setvar](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecodersetvar)
* [corecoder:cmd](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecodercmd)
* [corecoder:copyfile](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecodercopyfile)
* [corecoder:delfile](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderdelfile)
* [corecoder:delfolder](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderdelfolder)
* [corecoder:isfolder](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderisfolder)
* [corecoder:gettexturename](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecodergettexturename)
* [corecoder:getvar](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecodergetvar)
* [corecoder:execute](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderexecute)
### Builtin variables
* [corecoder:rpfolder](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderrpfolder)
* [corecoder:bpfolder](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderbpfolder)
* [corecoder:corefolder](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecodercorefolder)
* [corecoder:pluginsfolder](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderpluginsfolder)
* [corecoder:version](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderversion)
* [corecoder:isonline](https://github.com/Hanprogramer/CoreCoder-Releases/wiki/Plugins-Docs#corecoderisonline)

# Docs
## corecoder:plugins
This is the main part of your plugins. Core Coder will read from this file and applies it to the app. type: Object
```
"corecoder:plugins" : {
	"corecoder:init" : [
		"corecoder:setvar message Hello World!",
		"corecoder:print message"
	],
	"corecoder:buttons" : [
	],
	"corecoder:close":[
	],
	"corecoder:refresh" : [
	],
	"myfunction" : []
}
```

# Events / hooks
Hooks are placed inside "corecoder:plugins", type: array
## corecoder:init
Runs when your plugin is loaded
## corecoder:buttons
Runs when corecoder is creating the toolbar
## corecoder:close
Runs when corecoder is about to close
## corecoder:refresh
Runs when the window regains it's focus

# Methods 
## corecoder:print
`corecoder:print <message...>`

## corecoder:setvar
`corecoder:setvar <varname> <value>`

## corecoder:cmd
`corecoder:cmd <command>`

## corecoder:copyfile
`corecoder:copyfile <srcfile> <dstfile>`

## corecoder:delfile
`corecoder:delfile <path>`

## corecoder:delfolder
`corecoder:delfolder <path>`

## corecoder:isfolder
`corecoder:isfolder #returns: bool`

## corecoder:gettexturename
`corecoder:gettexturename <name> #returns: string`

## corecoder:getvar
`corecoder:getvar <varname> #returns: any`

## corecoder:execute
`corecoder:execute <function name>`

# Builtin variables
Can be get from `corecoder:getvar <name>`.
### corecoder:rpfolder
### corecoder:bpfolder
### corecoder:corefolder
### corecoder:pluginsfolder
### corecoder:version
### corecoder:isonline