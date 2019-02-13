### .modules 
Lists all bot command modules.

>USAGE
* .modules

***

### .commands
List all of the bot's commands from a certain module. 
You can either specify the full name or only the first few letters of the module name.

>OPTIONS
* --view (-v) Specifies how to output the list of commands. 
* 0 - Hide commands which you can't use, 
* 1 - Cross out commands which you can't use, 
* 2 - Show all.

>USAGE
* .cmds Admin
* .cmds Admin --view 1

***

### .help
Either shows a help message for a single command, or 
a help message for all commands if no parameters are specified.

>USAGE
* .help
* .h .cmds
* .h

***

### .hgit
HELP
Generates the commandlist.md file.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .hgit

***

### .donate
Instructions for helping the project financially.

>USAGE
* .donate