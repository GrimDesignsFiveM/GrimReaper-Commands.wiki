### .verbose
Sets whether to show when a command/module is blocked.

>USAGE
* .verbose true

***

### .permrole
Sets a role which can change permissions. Supply no parameters to see the current one. Type 'reset' instead of the role name to reset the currently set permission role. Users with Administrator server permissions can use permission commands regardless of whether they have the specified role. There is no default permission role.


>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .pr Some Role
* .pr reset

***

### .listperms
Lists whole permission chain with their indexes. You can specify an optional page number if there are a lot of permissions.

>USAGE
* .lp
* .lp 3

***

### .removeperm
Removes a permission from a given position in the Permissions list.

>USAGE
* .rp 1

***

### .moveperm
Moves permission from one position to another in the Permissions list.

>USAGE
* .mp 2 4

***

### .srvrcmd
Sets a command's permission at the server level.

>USAGE
* .sc "command name" disable

***

### .srvrmdl
Sets a module's permission at the server level.

>USAGE
* .sm ModuleName enable

***

### .usrcmd
Sets a command's permission at the user level.

>USAGE
* .uc "command name" enable SomeUsername

***

### .usrmdl
Sets a module's permission at the user level.

>USAGE
* .um ModuleName enable SomeUsername

***

### .rolecmd
Sets a command's permission at the role level.

>USAGE
* .rc "command name" disable MyRole

***

### .rolemdl
Sets a module's permission at the role level.


>USAGE
* .rm ModuleName enable MyRole

***

### .chnlcmd
Sets a command's permission at the channel level.

>USAGE
* .cc "command name" enable SomeChannel

***

### .chnlmdl
Sets a module's permission at the channel level.

>USAGE
* .cm ModuleName enable SomeChannel

***

### .allchnlmdls
Enable or disable all modules in a specified channel.

>USAGE
* .acm enable #SomeChannel

***

### .allrolemdls
Enable or disable all modules for a specific role.

>USAGE
* .arm [enable/disable] MyRole

***

### .allusrmdls
Enable or disable all modules for a specific user.

>USAGE
* .aum enable @someone

***

### .allsrvrmdls
Enable or disable all modules for your server.

>USAGE
* .asm [enable/disable]

***

### .ubl
Either [add]s or [rem]oves a user specified by a Mention or an ID from a blacklist.


>REQUIRES
* BOT OWNER ONLY

>USAGE
* .ubl add @SomeUser
* .ubl rem 12312312313

***

### .cbl
Either [add]s or [rem]oves a channel specified by an ID from a blacklist.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .cbl rem 12312312312

***

### .sbl
Either [add]s or [rem]oves a server specified by a Name or an ID from a blacklist.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .sbl add 12312321312
* .sbl rem SomeTrashServer

***

### .cmdcooldown
Sets a cooldown per user for a command. Set it to 0 to remove the cooldown.

>USAGE
* .cmdcd "some cmd" 5

***

### .allcmdcooldowns
Shows a list of all commands and their respective cooldowns.

>USAGE
* .acmdcds

***

### .fwclear
Deletes all filtered words on this server.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .fwclear

***

### .srvrfilterinv
Toggles automatic deletion of invites posted in the server. Does not affect the Bot Owner.

>USAGE
* .sfi

***

### .chnlfilterinv
Toggles automatic deletion of invites posted in the channel. Does not negate the .srvrfilterinv enabled setting. Does not affect the Bot Owner.

>USAGE
* .cfi

***

### .srvrfilterwords
Toggles automatic deletion of messages containing filtered words on the server. Does not affect the Bot Owner.

>USAGE
* .sfw

***

### .chnlfilterwords
Toggles automatic deletion of messages containing filtered words on the channel. Does not negate the .srvrfilterwords enabled setting. Does not affect the Bot Owner.

>USAGE
* .cfw

***

### .fw
Adds or removes (if it exists) a word from the list of filtered words. Use.sfw or .cfw to toggle filtering.

>USAGE
.fw poop

***

### .lstfilterwords
Shows a list of filtered words.

>USAGE
* .lfw

***

### .listglobalperms
Lists global permissions set by the bot owner.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .lgp
.globalmodule
Toggles whether a module can be used on any server.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .gmod nsfw

***

### .globalcommand
Toggles whether a command can be used on any server.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .gcmd .stats

***

### .resetperms
Resets the bot's permissions module on this server to the default value.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .resetperms

***

### .resetglobalperms
Resets global permissions set by bot owner.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .resetglobalperms