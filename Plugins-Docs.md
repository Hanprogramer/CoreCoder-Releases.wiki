# Events / hooks
## 
## corecoder:buttons
## corecoder:close
## corecoder:refresh
[asd](www.google.com)
# Methods 
## corecoder:print
## corecoder:setvar
## corecoder:cmd
## corecoder:copyfile
## corecoder:delfile
## corecoder:delfolder
## corecoder:isfolder
## corecoder:gettexturename
## corecoder:getvar

# Welcome!
Welcome! This is the plugins system documentation for Core Coder (since v1.1.0). You can find tutorials, tips, howtos, and other cool things.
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