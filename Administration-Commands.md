### .delmsgoncmd
Toggles the automatic deletion of the user's successful command message to prevent chat flood. You can use it either as a server toggle, channel whitelist, or channel blacklist, as channel option has 3 settings: Enable (always do it on this channel), Disable (never do it on this channel), and Inherit (respect server setting). Use list parameter to see the current states.
> REQUIRES
* ADMINISTRATOR SERVER PERMISSION

> USAGE
* delmsgoncmd

* delmsgoncmd channel enable

* delmsgoncmd channel inherit

* delmsgoncmd list

***

### .deafen
Deafens mentioned user or users.
>REQUIRES
* DEAFENMEMBERS SERVER PERMISSION
> USAGE
* .deaf "@Someguy"
* .deaf "@Someguy" "@Someguy"

***

### .undeafen
Undeafens mentioned user or users.

>REQUIRES
* DEAFENMEMBERS SERVER PERMISSION

>USAGE

* .undef "@Someguy"
* .undef "@Someguy" "@Someguy"

***

### .delvoichanl
Deletes a voice channel with a given name.

> REQUIRES
* MANAGECHANNELS SERVER PERMISSION

>USAGE
* .dvch VoiceChannelName

***

### .creatvoichanl
Creates a new voice channel with a given name.

>REQUIRES
* MANAGECHANNELS SERVER PERMISSION

>USAGE 
* .cvch VoiceChannelName

***

### .deltxtchanl
Deletes a text channel with a given name.

>REQUIRES
* MANAGECHANNELS SERVER PERMISSION

>USAGE
* .dtch TextChannelName

***

### .creatxtchanl
Creates a new text channel with a given name.

>REQUIRES
* MANAGECHANNELS SERVER PERMISSION

>USAGE
* .ctch TextChannelName

***

### .settopic
Sets a topic on the current channel.

>REQUIRES
* MANAGECHANNELS SERVER PERMISSION

>USAGE
* .st My new topic

***

### .setchanlname
Changes the name of the current channel.

>REQUIRES
* MANAGECHANNELS SERVER PERMISSION

>USAGE
* .schn NewName

***

### .edit
Edits bot's message, you have to specify message ID and new text. Supports embeds.

>REQUIRES
* MANAGEMESSAGES SERVER PERMISSION

>USAGE
* .edit 7479498384 Hi :^)

***

### .autoassignrole
Automaticaly assigns a specified role to every user who joins the server. Provide no parameters to disable.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .aar
* .aar RoleName

***

### .sqlselect
Executes provided sql query and returns the results. Dangerous.

>REQUIRES
* BOT OWNER/DEV ONLY

>USAGE
* .sqlselect SELECT * FROM DiscordUser LIMIT 5

***

### .sqlexec
Executes provided sql command and returns the number of affected rows. Dangerous.

>REQUIRES
* BOT OWNER ONLY

>USAGE 
* .sqlexec UPDATE DiscordUser SET CurrencyAmount=CurrencyAmount+1234

***
### .deletewaifus
Deletes everything from WaifuUpdates, WaifuItem and WaifuInfo tables.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .deletewaifus

***

### .deletewaifu

Deletes everything from WaifuUpdates, WaifuItem and WaifuInfo tables for the specified user. Also makes specified user's waifus free.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .deletewaifus

***

### .deletecurrency
Deletes everything from Currency and CurrencyTransactions.

>REQUIRES
* BOT OWNER ONLY

>USAGE
* .deletecurrency

***

### .deleteplaylists
ADMINISTRATION
Deletes everything from MusicPlaylists.
REQUIRES
BOT OWNER ONLY
.deleteplaylists
.deleteexp
ADMINISTRATION
deleteexp
REQUIRES
BOT OWNER ONLY
deleteexp
.gvc
ADMINISTRATION
Toggles game voice channel feature in the voice channel you're currently in. Users who join the game voice channel will get automatically redirected to the voice channel with the name of their current game, if it exists. Can't move users to channels that the bot has no connect permission for. One per server.
REQUIRES
ADMINISTRATOR SERVER PERMISSION
.gvc
.languageset
ADMINISTRATION
Sets this server's response language. If bot's response strings have been translated to that language, bot will use that language in this server. Reset by using default as the locale name. Provide no parameters to see currently set language.
.langset de-DE
.langset default
.langsetdefault
ADMINISTRATION
Sets the bot's default response language. All servers which use a default locale will use this one. Setting to default will use the host's current culture. Provide no parameters to see currently set language.
.langsetd en-US
.langsetd default
.languageslist
ADMINISTRATION
List of languages for which translation (or part of it) exist atm.
.langli
.logserver
ADMINISTRATION
Enables or Disables ALL log events. If enabled, all log events will log to this channel.
REQUIRES
ADMINISTRATOR SERVER PERMISSIONBOT OWNER ONLY
.logserver enable
.logserver disable
.logignore
ADMINISTRATION
Toggles whether the .logserver command ignores this channel. Useful if you have hidden admin channel and public log channel.
REQUIRES
ADMINISTRATOR SERVER PERMISSIONBOT OWNER ONLY
.logignore
.logevents
ADMINISTRATION
Shows a list of all events you can subscribe to with .log
REQUIRES
ADMINISTRATOR SERVER PERMISSIONBOT OWNER ONLY
.logevents
.log
ADMINISTRATION
Toggles logging event. Disables it if it is active anywhere on the server. Enables if it isn't active. Use .logevents to see a list of all events you can subscribe to.
REQUIRES
ADMINISTRATOR SERVER PERMISSIONBOT OWNER ONLY
.log userpresence
.log userbanned
.setmuterole
ADMINISTRATION
Sets a name of the role which will be assigned to people who should be muted. Default is nadeko-mute.
REQUIRES
MANAGEROLES SERVER PERMISSION
.setmuterole Silenced
.mute
ADMINISTRATION
Mutes a mentioned user both from speaking and chatting. You can also specify time string for how long the user should be muted.
REQUIRES
MANAGEROLES SERVER PERMISSIONMUTEMEMBERS SERVER PERMISSION
.mute @Someone
.mute 1h30m @Someone
.unmute
ADMINISTRATION
Unmutes a mentioned user previously muted with .mute command.
REQUIRES
MANAGEROLES SERVER PERMISSIONMUTEMEMBERS SERVER PERMISSION
.unmute @Someone
.chatmute
ADMINISTRATION
Prevents a mentioned user from chatting in text channels.
REQUIRES
MANAGEROLES SERVER PERMISSION
.chatmute @Someone
.chatunmute
ADMINISTRATION
Removes a mute role previously set on a mentioned user with .chatmute which prevented him from chatting in text channels.
REQUIRES
MANAGEROLES SERVER PERMISSION
.chatunmute @Someone
.voicemute
ADMINISTRATION
Prevents a mentioned user from speaking in voice channels.
REQUIRES
MUTEMEMBERS SERVER PERMISSION
.voicemute @Someone
.voiceunmute
ADMINISTRATION
Gives a previously voice-muted user a permission to speak.
REQUIRES
MUTEMEMBERS SERVER PERMISSION
.voiceunmute @Someguy
.rotateplaying
ADMINISTRATION
Toggles rotation of playing status of the dynamic strings you previously specified.
REQUIRES
BOT OWNER ONLY
.ropl
.addplaying
ADMINISTRATION
Adds a specified string to the list of playing strings to rotate. You have to pick either 'Playing', 'Watching' or 'Listening' as the first parameter. Supported placeholders: %servers%, %users%, %playing%, %queued%, %time%, %shardid%, %shardcount%, %shardguilds%.
REQUIRES
BOT OWNER ONLY
.adpl Playing with you
.adpl Watching you sleep
.listplaying
ADMINISTRATION
Lists all playing statuses with their corresponding number.
REQUIRES
BOT OWNER ONLY
.lipl
.removeplaying
ADMINISTRATION
Removes a playing string on a given number.
REQUIRES
BOT OWNER ONLY
.rmpl
.prefix
ADMINISTRATION
Sets this server's prefix for all bot commands. Provide no parameters to see the current server prefix. Setting prefix requires Administrator server permission.
.prefix +
.defprefix
ADMINISTRATION
Sets bot's default prefix for all bot commands. Provide no parameters to see the current default prefix. This will not change this server's current prefix.
REQUIRES
BOT OWNER ONLY
.defprefix +
.antiraid
ADMINISTRATION
Sets an anti-raid protection on the server. Provide no parameters to disable. First parameter is number of people which will trigger the protection. Second parameter is a time interval in which that number of people needs to join in order to trigger the protection, and third parameter is punishment for those people (Kick, Ban, Mute)
REQUIRES
ADMINISTRATOR SERVER PERMISSION
.antiraid 5 20 Kick
.antiraid
.antispam
ADMINISTRATION
Stops people from repeating same message X times in a row. Provide no parameters to disable. You can specify to either mute, kick or ban the offenders. If you're using mute, you can add a number of seconds at the end to use a timed mute. Max message count is 10.
REQUIRES
ADMINISTRATOR SERVER PERMISSION
.antispam 3 Mute
.antispam 4 Kick
.antispam
.antispamignore
ADMINISTRATION
Toggles whether antispam ignores current channel. Antispam must be enabled.
REQUIRES
ADMINISTRATOR SERVER PERMISSION
.antispamignore
.antilist
ADMINISTRATION
Shows currently enabled protection features.
.antilist
.prune
ADMINISTRATION
.prune removes all Nadeko's messages in the last 100 messages. .prune X removes last X number of messages from the channel (up to 100). .prune @Someone removes all Someone's messages in the last 100 messages. .prune @Someone X removes last X number of 'Someone's' messages in the channel. You can use the -s / --safe parameter at the end to only prune messages that are not pinned.
.prune
.prune -s
.prune 5
.prune 5 --safe
.prune @Someone
.prune @Someone --safe
.prune @Someone X
.prune @Someone X -s
.reactionroles
ADMINISTRATION
Specify role names and server emojis with which they're represented, the bot will then add those emojis to the previous message in the channel, and users will be able to get the roles by clicking on the emoji. You can set 'excl' as the first parameter to make them exclusive. You can have up to 5 of these enabled on one server at a time.
REQUIRES
MANAGEROLES SERVER PERMISSION
.reactionroles Gamer :SomeServerEmoji: Streamer :Other: Watcher :Other2:
.reactionroles excl Horde :Horde: Alliance :Alliance:
.reactionroleslist
ADMINISTRATION
Lists all ReactionRole messages on this channel and their indexes.
REQUIRES
MANAGEROLES SERVER PERMISSION
.reactionroleslist
.reactionrolesremove
ADMINISTRATION
Removed a ReactionRole message on the specified index.
REQUIRES
MANAGEROLES SERVER PERMISSION
.rerorm 1
.setrole
ADMINISTRATION
Sets a role for a given user.
REQUIRES
MANAGEROLES SERVER PERMISSION
.sr @User Guest
.removerole
ADMINISTRATION
Removes a role from a given user.
REQUIRES
MANAGEROLES SERVER PERMISSION
.rr @User Admin
.renamerole
ADMINISTRATION
Renames a role. The role you are renaming must be lower than bot's highest role.
REQUIRES
MANAGEROLES SERVER PERMISSION
.renr "First role" SecondRole
.removeallroles
ADMINISTRATION
Removes all roles from a mentioned user.
REQUIRES
MANAGEROLES SERVER PERMISSION
.rar @User
.createrole
ADMINISTRATION
Creates a role with a given name.
REQUIRES
MANAGEROLES SERVER PERMISSION
.cr Awesome Role
.deleterole
ADMINISTRATION
Deletes a role with a given name.
REQUIRES
MANAGEROLES SERVER PERMISSION
.dr Awesome Role
.rolehoist
ADMINISTRATION
Toggles whether this role is displayed in the sidebar or not.
REQUIRES
MANAGEROLES SERVER PERMISSION
.rh Guests
.rh "Space Wizards"
.rolecolor
ADMINISTRATION
Set a role's color using its hex value. Provide no color in order to see the hex value of the color of the specified role.
.roleclr Admin
.roleclr Admin ffba55
.mentionrole
ADMINISTRATION
Mentions a role. If the role is not mentionable, bot will make it mentionable for a moment.
REQUIRES
MENTIONEVERYONE SERVER PERMISSION
.menro RoleName
.adsarm
ADMINISTRATION
Toggles the automatic deletion of confirmations for .iam and .iamn commands.
REQUIRES
MANAGEMESSAGES SERVER PERMISSION
.adsarm
.asar
ADMINISTRATION
Adds a role to the list of self-assignable roles. You can also specify a group. If 'Exclusive self-assignable roles' feature is enabled, users will be able to pick one role per group.
REQUIRES
MANAGEROLES SERVER PERMISSION
.asar Gamer
.asar 1 Alliance
.asar 1 Horde
.sargn
ADMINISTRATION
Sets a self assignable role group name. Provide no name to remove.
REQUIRES
MANAGEROLES SERVER PERMISSION
.sargn 1 Faction
.sargn 2
.rsar
ADMINISTRATION
Removes a specified role from the list of self-assignable roles.
REQUIRES
MANAGEROLES SERVER PERMISSION
.rsar
.lsar
ADMINISTRATION
Lists self-assignable roles. Shows 20 roles per page.
.lsar
.lsar 2
.togglexclsar
ADMINISTRATION
Toggles whether the self-assigned roles are exclusive. While enabled, users can only have one self-assignable role per group.
REQUIRES
MANAGEROLES SERVER PERMISSION
.tesar
.rolelevelreq
ADMINISTRATION
Set a level requirement on a self-assignable role.
REQUIRES
MANAGEROLES SERVER PERMISSION
.rlr 5 SomeRole
.iam
ADMINISTRATION
Adds a role to you that you choose. Role must be on a list of self-assignable roles.
.iam Gamer
.iamnot
ADMINISTRATION
Removes a specified role from you. Role must be on a list of self-assignable roles.
.iamn Gamer
.updatescheck
ADMINISTRATION
Select which kind of updates you want to be notified of every 8 hours. You can specify 'release' to check only for new windows releases, 'commit' to be notified of new commits, or 'none' to not get notified.
REQUIRES
BOT OWNER ONLY
.updatescheck commit
.updatescheck release
.scadd
ADMINISTRATION
Adds a command to the list of commands which will be executed automatically in the current channel, in the order they were added in, by the bot when it startups up.
REQUIRES
BOT OWNER ONLY
.scadd .stats
.autocmdadd
ADMINISTRATION
Adds a command to the list of commands which will be executed automatically every X seconds.
REQUIRES
BOT OWNER ONLY
.autocmdadd 60 .prune 1000
.sclist
ADMINISTRATION
Lists all startup commands in the order they will be executed in.
REQUIRES
BOT OWNER ONLY
.sclist
.autocmds
ADMINISTRATION
Lists all auto commands and the intervals in which they execute.
REQUIRES
BOT OWNER ONLY
.autolist
.wait
ADMINISTRATION
Used only as a startup command. Waits a certain number of miliseconds before continuing the execution of the following startup commands.
REQUIRES
BOT OWNER ONLY
.wait 3000
.scrm
ADMINISTRATION
Removes a startup or auto command with the provided index.
REQUIRES
BOT OWNER ONLY
.scrm 3
.scclr
ADMINISTRATION
Removes all startup commands.
REQUIRES
BOT OWNER ONLY
.scclr
.fwmsgs
ADMINISTRATION
Toggles forwarding of non-command messages sent to bot's DM to the bot owners
REQUIRES
BOT OWNER ONLY
.fwmsgs
.fwtoall
ADMINISTRATION
Toggles whether messages will be forwarded to all bot owners or only to the first one specified in the credentials.json file
REQUIRES
BOT OWNER ONLY
.fwtoall
.shardstats
ADMINISTRATION
Stats for shards. Paginated with 25 shards per page.
.shardstats
.shardstats 2
.restartshard
ADMINISTRATION
Try (re)connecting a shard with a certain shardid when it dies. No one knows will it work. Keep an eye on the console for errors.
REQUIRES
BOT OWNER ONLY
.restartshard 2
.leave
ADMINISTRATION
Makes Nadeko leave the server. Either server name or server ID is required.
REQUIRES
BOT OWNER ONLY
.leave 123123123331
.die
ADMINISTRATION
Shuts the bot down.
REQUIRES
BOT OWNER ONLY
.die
.restart
ADMINISTRATION
Restarts the bot. Might not work.
REQUIRES
BOT OWNER ONLY
.restart
.setname
ADMINISTRATION
Gives the bot a new name.
REQUIRES
BOT OWNER ONLY
.newnm BotName
.setnick
ADMINISTRATION
Changes the nickname of the bot on this server. You can also target other users to change their nickname.
REQUIRES
MANAGENICKNAMES SERVER PERMISSION
.setnick BotNickname
.setnick @SomeUser New Nickname
.setstatus
ADMINISTRATION
Sets the bot's status. (Online/Idle/Dnd/Invisible)
REQUIRES
BOT OWNER ONLY
.setstatus Idle
.setavatar
ADMINISTRATION
Sets a new avatar image for the NadekoBot. Parameter is a direct link to an image.
REQUIRES
BOT OWNER ONLY
.setav http://i.imgur.com/xTG3a1I.jpg
.setgame
ADMINISTRATION
Sets the bots game status to either Playing, Listening, or Watching.
REQUIRES
BOT OWNER ONLY
.setgame Playing with snakes.
.setgame Watching anime.
.setgame Listening music.
.setstream
ADMINISTRATION
Sets the bots stream. First parameter is the twitch link, second parameter is stream name.
REQUIRES
BOT OWNER ONLY
.setstream TWITCHLINK Hello
.send
ADMINISTRATION
Sends a message to someone on a different server through the bot. Separate server and channel/user ids with | and prefix the channel id with c: and the user id with u:.
REQUIRES
BOT OWNER ONLY
.send serverid|c:channelid message
.send serverid|u:userid message
.imagesreload
ADMINISTRATION
Reloads images bot is using. Safe to use even when bot is being used heavily.
REQUIRES
BOT OWNER ONLY
.imagesreload
.botconfigreload
ADMINISTRATION
Reloads bot configuration in case you made changes to the BotConfig table either with .sqlexec or manually in the .db file.
REQUIRES
BOT OWNER ONLY
.botconfigreload
.greetdel
ADMINISTRATION
Sets the time it takes (in seconds) for greet messages to be auto-deleted. Set it to 0 to disable automatic deletion.
REQUIRES
MANAGESERVER SERVER PERMISSION
.greetdel 0
.greetdel 30
.greet
ADMINISTRATION
Toggles anouncements on the current channel when someone joins the server.
REQUIRES
MANAGESERVER SERVER PERMISSION
.greet
.greetmsg
ADMINISTRATION
Sets a new join announcement message which will be shown in the server's channel. Type %user% if you want to mention the new member. Using it with no message will show the current greet message. You can use embed json from https://embedbuilder.nadekobot.me/ instead of a regular text, if you want the message to be embedded.
REQUIRES
MANAGESERVER SERVER PERMISSION
.greetmsg Welcome, %user%.
.greetdm
ADMINISTRATION
Toggles whether the greet messages will be sent in a DM (This is separate from greet - you can have both, any or neither enabled).
REQUIRES
MANAGESERVER SERVER PERMISSION
.greetdm
.greetdmmsg
ADMINISTRATION
Sets a new join announcement message which will be sent to the user who joined. Type %user% if you want to mention the new member. Using it with no message will show the current DM greet message. You can use embed json from https://embedbuilder.nadekobot.me instead of a regular text, if you want the message to be embedded.
REQUIRES
MANAGESERVER SERVER PERMISSION
.greetdmmsg Welcome to the server, %user%
.bye
ADMINISTRATION
Toggles anouncements on the current channel when someone leaves the server.
REQUIRES
MANAGESERVER SERVER PERMISSION
.bye
.byemsg
ADMINISTRATION
Sets a new leave announcement message. Type %user% if you want to show the name the user who left. Type %id% to show id. Using this command with no message will show the current bye message. You can use embed json from https://embedbuilder.nadekobot.me/ instead of a regular text, if you want the message to be embedded.
REQUIRES
MANAGESERVER SERVER PERMISSION
.byemsg %user% has left.
.byedel
ADMINISTRATION
Sets the time it takes (in seconds) for bye messages to be auto-deleted. Set it to 0 to disable automatic deletion.
REQUIRES
MANAGESERVER SERVER PERMISSION
.byedel 0
.byedel 30
.timezones
ADMINISTRATION
Lists all timezones available on the system to be used with .timezone.
.timezones
.timezone
ADMINISTRATION
Sets this guilds timezone. This affects bot's time output in this server (logs, etc..)
.timezone
.timezone GMT Standard Time
.warn
ADMINISTRATION
Warns a user.
REQUIRES
BANMEMBERS SERVER PERMISSION
.warn @b1nzy Very rude person
.warnlog
ADMINISTRATION
See a list of warnings of a certain user.
REQUIRES
BANMEMBERS SERVER PERMISSION
.warnlog @b1nzy
.warnlogall
ADMINISTRATION
See a list of all warnings on the server. 15 users per page.
REQUIRES
BANMEMBERS SERVER PERMISSION
.warnlogall
.warnlogall 2
.warnclear
ADMINISTRATION
Clears all warnings from a certain user. You can specify a number to clear a specific one.
REQUIRES
BANMEMBERS SERVER PERMISSION
.warnclear @PoorDude 3
.warnclear @PoorDude
.warnpunish
ADMINISTRATION
Sets a punishment for a certain number of warnings. You can specify a time string after 'Ban' or 'Mute' punishment to make it a temporary mute/ban. Provide no punishment to remove.
REQUIRES
BANMEMBERS SERVER PERMISSION
.warnp 5 Ban
.warnp 3
.warnp 5 Mute 2d12h
.warnpunishlist
ADMINISTRATION
Lists punishments for warnings.
.warnpunishlist
.ban
ADMINISTRATION
Bans a user by ID or name with an optional message. You can specify a time string before the user name to ban the user temporarily.
REQUIRES
BANMEMBERS SERVER PERMISSION
.b "@some Guy" Your behaviour is toxic.
.b 1d12h @b1nzy Come back when u chill
.unban
ADMINISTRATION
Unbans a user with the provided user#discrim or id.
REQUIRES
BANMEMBERS SERVER PERMISSION
.unban kwoth#1234
.unban 123123123
.softban
ADMINISTRATION
Bans and then unbans a user by ID or name with an optional message.
REQUIRES
KICKMEMBERS SERVER PERMISSIONMANAGEMESSAGES SERVER PERMISSION
.sb "@some Guy" Your behaviour is toxic.
.kick
ADMINISTRATION
Kicks a mentioned user.
REQUIRES
KICKMEMBERS SERVER PERMISSION
.k "@some Guy" Your behaviour is toxic.
.masskill
ADMINISTRATION
Specify a new-line separated list of userid reason. You can use Username#discrim instead of UserId. Specified users will be banned from the current server, blacklisted from the bot, and have all of their flowers taken away.
REQUIRES
BANMEMBERS SERVER PERMISSIONBOT OWNER ONLY
.masskill BadPerson#1234 Toxic person
.vcrole
ADMINISTRATION
Sets or resets a role which will be given to users who join the voice channel you're in when you run this command. Provide no role name to disable. You must be in a voice channel to run this command.
REQUIRES
MANAGEROLES SERVER PERMISSION
.vcrole SomeRole
.vcrole
.vcrolelist
ADMINISTRATION
Shows a list of currently set voice channel roles.
.vcrolelist