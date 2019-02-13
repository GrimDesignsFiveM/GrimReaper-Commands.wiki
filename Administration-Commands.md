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
* **BOT OWNER ONLY**

>USAGE 
* .sqlexec UPDATE DiscordUser SET CurrencyAmount=CurrencyAmount+1234

***
### .deletewaifus
Deletes everything from WaifuUpdates, WaifuItem and WaifuInfo tables.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .deletewaifus

***

### .deletewaifu

Deletes everything from WaifuUpdates, WaifuItem and WaifuInfo tables for the specified user. Also makes specified user's waifus free.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .deletewaifus

***

### .deletecurrency
Deletes everything from Currency and CurrencyTransactions.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .deletecurrency

***

### .deleteplaylists
Deletes everything from MusicPlaylists.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .deleteplaylists

***

### .deleteexp
deleteexp

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .deleteexp

***

### .gvc
Toggles game voice channel feature in the voice channel you're currently in. Users who join the game voice channel will get automatically redirected to the voice channel with the name of their current game, if it exists. Can't move users to channels that the bot has no connect permission for. One per server.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .gvc

***

### .languageset
Sets this server's response language. If bot's response strings have been translated to that language, bot will use that language in this server. Reset by using default as the locale name. Provide no parameters to see currently set language.

>USAGE
* .langset de-DE
* .langset default

***

### .langsetdefault
Sets the bot's default response language. All servers which use a default locale will use this one. Setting to default will use the host's current culture. Provide no parameters to see currently set language.

>USAGE
* .langsetd en-US
* .langsetd default

***

### .languageslist
List of languages for which translation (or part of it) exist atm.

>USAGE
* .langli

***

### .logserver
Enables or Disables ALL log events. If enabled, all log events will log to this channel.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION
* **BOT OWNER ONLY**

>USAGE 
* .logserver enable
* .logserver disable

***

### .logignore
Toggles whether the .logserver command ignores this channel. 
Useful if you have hidden admin channel and public log channel.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION
* **BOT OWNER ONLY**

>USAGE
* .logignore

***

### .logevents
Shows a list of all events you can subscribe to with .log

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION
* **BOT OWNER ONLY**

>USAGE
* .logevents

***

### .log
Toggles logging event. Disables it if it is active anywhere on the server. 
Enables if it isn't active. Use .logevents to see a list of all events you can subscribe to.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION
* **BOT OWNER ONLY**

>USAGE 
* .log userpresence
* .log userbanned

***

### .setmuterole
Sets a name of the role which will be assigned to people who should be muted. Default is nadeko-mute.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE 
* .setmuterole Silenced

***

###.mute
Mutes a mentioned user both from speaking and chatting. 
You can also specify time string for how long the user should be muted.

>REQUIRES
* MANAGEROLES SERVER PERMISSION
* MUTEMEMBERS SERVER PERMISSION

>USAGE
* .mute @Someone
* .mute 1h30m @Someone

***

### .unmute
Unmutes a mentioned user previously muted with .mute command.

>REQUIRES
* MANAGEROLES SERVER PERMISSION
* MUTEMEMBERS SERVER PERMISSION

>USAGE
* .unmute @Someone

***

### .chatmute
Prevents a mentioned user from chatting in text channels.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .chatmute @Someone

***

### .chatunmute
Removes a mute role previously set on a mentioned user with 
.chatmute which prevented him from chatting in text channels.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .chatunmute @Someone

***

### .voicemute
Prevents a mentioned user from speaking in voice channels.

> REQUIRES
* MUTEMEMBERS SERVER PERMISSION

>USAGE
* .voicemute @Someone

***

### .voiceunmute
ADMINISTRATION
Gives a previously voice-muted user a permission to speak.

>REQUIRES
* MUTEMEMBERS SERVER PERMISSION

>USAGE
* .voiceunmute @Someguy

***

### .rotateplaying
Toggles rotation of playing status of the dynamic strings you previously specified.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .ropl

***

### .addplaying
Adds a specified string to the list of playing strings to rotate. You have to pick either 'Playing', 'Watching' or 'Listening' as the first parameter. Supported placeholders: %servers%, %users%, %playing%, %queued%, %time%, %shardid%, %shardcount%, %shardguilds%.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .adpl Playing with you
* .adpl Watching you sleep

***

### .listplaying
Lists all playing statuses with their corresponding number.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .lipl

***

### .removeplaying
Removes a playing string on a given number.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
.rmpl

***

### .prefix
Sets this server's prefix for all bot commands. 
Provide no parameters to see the current server prefix. 

>REQUIRES
* ADMINISTRATOR SERVER PERMISSIONS

>USAGE
* .prefix newprefix
* .prefix

***

.defprefix
Sets bot's default prefix for all bot commands. 
Provide no parameters to see the current default prefix. 
This will not change this server's current prefix.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .defprefix + prefix
* .defprefix 

***

### .antiraid
Sets an anti-raid protection on the server. Provide no parameters to disable. First parameter is number of people which will trigger the protection. Second parameter is a time interval in which that number of people needs to join in order to trigger the protection, and third parameter is punishment for those people (Kick, Ban, Mute)

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .antiraid 5 20 Kick
* .antiraid

***

### .antispam
Stops people from repeating same message X times in a row. Provide no parameters to disable. You can specify to either mute, kick or ban the offenders. If you're using mute, you can add a number of seconds at the end to use a timed mute. Max message count is 10.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .antispam 3 Mute
* .antispam 4 Kick
* .antispam

***

### .antispamignore
Toggles whether antispam ignores current channel. Antispam must be enabled.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .antispamignore

***

### .antilist
Shows currently enabled protection features.

>USAGE
* .antilist

***

### .prune
.prune removes all GrimBots messages in the last 100 messages. .prune X removes last X number of messages from the channel (up to 100). .prune @Someone removes all Someone's messages in the last 100 messages. .prune @Someone X removes last X number of 'Someone's' messages in the channel. You can use the -s / --safe parameter at the end to only prune messages that are not pinned.

>USAGE
* .prune
* .prune -s
* .prune 5
* .prune 5 --safe
* .prune @Someone
* .prune @Someone --safe
* .prune @Someone X
* .prune @Someone X -s

***

### .reactionroles
Specify role names and server emojis with which they're represented, the bot will then add those emojis to the previous message in the channel, and users will be able to get the roles by clicking on the emoji. You can set 'excl' as the first parameter to make them exclusive. You can have up to 5 of these enabled on one server at a time.

>REQUIRES
*MANAGEROLES SERVER PERMISSION

>USAGE
* .reactionroles Gamer :SomeServerEmoji: Streamer :Other: Watcher :Other2:
* .reactionroles excl Horde :Horde: Alliance :Alliance:

***

### .reactionroleslist
Lists all ReactionRole messages on this channel and their indexes.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .reactionroleslist

***

### .reactionrolesremove
Removed a ReactionRole message on the specified index.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .rerorm 1

***

### .setrole
Sets a role for a given user.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
.sr @User Guest

***

### .removerole
Removes a role from a given user.

> REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .rr @User Admin

***

### .renamerole
Renames a role. The role you are renaming must be lower than bot's highest role.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .renr "First role" SecondRole

***

### .removeallroles
Removes all roles from a mentioned user.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .rar @User

***

.createrole
Creates a role with a given name.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .cr Awesome Role

***

### .deleterole
Deletes a role with a given name.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .dr Awesome Role

***

### .rolehoist
Toggles whether this role is displayed in the sidebar or not.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .rh Guests
* .rh "Space Wizards"

***

### .rolecolor
Set a role's color using its hex value. Provide no color in order to see the hex value of the color of the specified role.

>USAGE
* .roleclr Admin
* .roleclr Admin ffba55

***

### .mentionrole
Mentions a role. If the role is not mentionable, bot will make it mentionable for a moment.

>REQUIRES
* MENTION EVERYONE SERVER PERMISSION

>USAGE
* .menro RoleName

***

### .adsarm
Toggles the automatic deletion of confirmations for .iam and .iamn commands.

>REQUIRES
* MANAGEMESSAGES SERVER PERMISSION

>USAGE
* .adsarm

***

### .asar
ADMINISTRATION
Adds a role to the list of self-assignable roles. You can also specify a group. If 'Exclusive self-assignable roles' feature is enabled, users will be able to pick one role per group.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .asar Gamer
* .asar 1 Alliance
* .asar 1 Horde

***

### .sargn
Sets a self assignable role group name. Provide no name to remove.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .sargn 1 Faction
* .sargn 2

***

### .rsar
Removes a specified role from the list of self-assignable roles.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .rsar

***

### .lsar
Lists self-assignable roles. Shows 20 roles per page.

>USAGE
* .lsar
* .lsar 2

***

### .togglexclsar
Toggles whether the self-assigned roles are exclusive. While enabled, users can only have one self-assignable role per group.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .tesar

***

.rolelevelreq
Set a level requirement on a self-assignable role.

>REQUIRES
* MANAGEROLES SERVER PERMISSION

>USAGE
* .rlr 5 SomeRole

***

### .iam
Adds a role to you that you choose. Role must be on a list of self-assignable roles.

>USAGE
* .iam Gamer

***

### .iamnot
Removes a specified role from you. Role must be on a list of self-assignable roles.

>USAGE
* .iamn Gamer

***

### .updatescheck
Select which kind of updates you want to be notified of every 8 hours. You can specify 'release' to check only for new windows releases, 'commit' to be notified of new commits, or 'none' to not get notified.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .updatescheck commit
* .updatescheck release

***

.scadd
Adds a command to the list of commands which will be executed automatically in the current channel, in the order they were added in, by the bot when it startups up.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .scadd .stats

***

### .autocmdadd
Adds a command to the list of commands which will be executed automatically every X seconds.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .autocmdadd 60 .prune 1000

***

### .sclist
Lists all startup commands in the order they will be executed in.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .sclist

***

### .autocmds
Lists all auto commands and the intervals in which they execute.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .autolist

***

### .wait
Used only as a startup command. Waits a certain number of miliseconds before continuing the execution of the following startup commands.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .wait 3000

***

### .scrm
Removes a startup or auto command with the provided index.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .scrm 3

***

### .scclr
Removes all startup commands.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .scclr

***

### .fwmsgs
Toggles forwarding of non-command messages sent to bot's DM to the bot owners

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .fwmsgs

***

### .fwtoall
Toggles whether messages will be forwarded to all bot owners or only to the first one specified in the credentials.json file

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .fwtoall

***

### .shardstats
Stats for shards. Paginated with 25 shards per page.

>USAGE
* .shardstats
* .shardstats 2

***

### .restartshard
Try (re)connecting a shard with a certain shardid when it dies. 
No one knows will it work. Keep an eye on the console for errors.

>REQUIRES
* B**OT OWNER ONLY**

>USAGE
* .restartshard 2

***

### .leave
Makes GrimBot leave the server. Either server name or server ID is required.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .leave 123123123331

***

### .die
Shuts the bot down.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .die

***

### .restart
Restarts the bot. Might not work.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .restart

***

### .setname
ADMINISTRATION
Gives the bot a new name.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .newnm BotName

***

### .setnick
Changes the nickname of the bot on this server. You can also target other users to change their nickname.

>REQUIRES
* MANAGENICKNAMES SERVER PERMISSION

>USAGE
* .setnick BotNickname
* .setnick @SomeUser New Nickname

***

### .setstatus
Sets the bot's status. (Online/Idle/Dnd/Invisible)

>REQUIRES
* **BOT OWNER ONLY**

>USAGE 
* .setstatus Idle

***

### .setavatar
Sets a new avatar image for the GrimBot. Parameter is a direct link to an image.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .setav http://i.imgur.com/xTG3a1I.jpg

***

### .setgame
Sets the bots game status to either Playing, Listening, or Watching.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .setgame Playing with snakes.
* .setgame Watching anime.
* .setgame Listening music.

***

### .setstream
Sets the bots stream. First parameter is the twitch link, second parameter is stream name.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .setstream TWITCHLINK Hello

***

### .send
Sends a message to someone on a different server through the bot. 
Separate server and channel/user ids with | and prefix the channel id with c: and the user id with u:.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .send serverid|c:channelid message
* .send serverid|u:userid message

***

### .imagesreload
Reloads images bot is using. Safe to use even when bot is being used heavily.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .imagesreload

***

### .botconfigreload
Reloads bot configuration in case you made changes to the BotConfig table 
either with .sqlexec or manually in the .db file.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .botconfigreload

***

### .greetdel
Sets the time it takes (in seconds) for greet messages to be auto-deleted. 
Set it to 0 to disable automatic deletion.

>REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .greetdel 0
* .greetdel 30

***

### .greet
Toggles anouncements on the current channel when someone joins the server.

>REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .greet

***

.greetmsg
Sets a new join announcement message which will be shown in the server's channel. Type %user% if you want to mention the new member. Using it with no message will show the current greet message.

> REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .greetmsg Welcome, %user%.

***

### .greetdm
Toggles whether the greet messages will be sent in a DM 
(This is separate from greet you can have both, any or neither enabled).

>REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .greetdm

.greetdmmsg
Sets a new join announcement message which will be sent to the user who joined. Type %user% if you want to mention the new member. Using it with no message will show the current DM greet message.

>REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .greetdmmsg Welcome to the server, %user%

***

### .bye
Toggles anouncements on the current channel when someone leaves the server.

>REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .bye

***

### .byemsg
Sets a new leave announcement message. Type %user% if you want to show the name the user who left. Type %id% to show id. Using this command with no message will show the current bye message.

>REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .byemsg %user% has left.

***

### .byedel
Sets the time it takes (in seconds) for bye messages to be auto-deleted. 
Set it to 0 to disable automatic deletion.

>REQUIRES
* MANAGESERVER SERVER PERMISSION

>USAGE
* .byedel 0
* .byedel 30

***

### .timezones
Lists all timezones available on the system to be used with .timezone.

>USAGE
* .timezones

***

### .timezone
Sets this guilds timezone. This affects bot's time output in this server (logs, etc..)

>USAGE
* .timezone
* .timezone GMT Standard Time

***

### .warn
Warns a user.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION

>USAGE
* .warn @b1nzy Very rude person

***

### .warnlog
See a list of warnings of a certain user.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION


>USAGE 
* .warnlog @b1nzy

***

### .warnlogall
See a list of all warnings on the server. 15 users per page.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION

>USAGE
* .warnlogall
* .warnlogall 2

***

### .warnclear
Clears all warnings from a certain user. You can specify a number to clear a specific one.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION

>USAGE
* .warnclear @PoorDude 3
* .warnclear @PoorDude

***

### .warnpunish
Sets a punishment for a certain number of warnings. You can specify a time string after 'Ban' or 'Mute' punishment to make it a temporary mute/ban. Provide no punishment to remove.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION

>USAGE
* .warnp 5 Ban
* .warnp 3
* .warnp 5 Mute 2d12h

***

### .warnpunishlist
Lists punishments for warnings.

>USAGE
* .warnpunishlist

***

### .ban
Bans a user by ID or name with an optional message. You can specify a time string before the user name to ban the user temporarily.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION

>USAGE
* .b "@some Guy" Your behaviour is toxic.
* .b 1d12h @b1nzy Come back when u chill

***

### .unban
Unbans a user with the provided user#discrim or id.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION

>USAGE
* .unban kwoth#1234
* .unban 123123123

***

### .softban
Bans and then unbans a user by ID or name with an optional message.

>REQUIRES
* KICK MEMBERS SERVER PERMISSION
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .sb "@some Guy" Your behaviour is toxic.

***

### .kick
Kicks a mentioned user.

>REQUIRES
*KICK MEMBERS SERVER PERMISSION

>USAGE
* .k "@some Guy" Your behaviour is toxic.

***

### .masskill
Specify a new-line separated list of userid reason. You can use Username#discrim instead of UserId. Specified users will be banned from the current server, blacklisted from the bot, and have all of their flowers taken away.

>REQUIRES
* BAN MEMBERS SERVER PERMISSION
* **BOT OWNER ONLY**

>USAGE
* .masskill BadPerson#1234 Toxic person

***

### .vcrole
Sets or resets a role which will be given to users who join the voice channel you're in when you run this command. Provide no role name to disable. You must be in a voice channel to run this command.

REQUIRES
* MANAGE ROLES SERVER PERMISSION

>USAGE
* .vcrole SomeRole
* .vcrole

***

### .vcrolelist
Shows a list of currently set voice channel roles.

>USAGE
* .vcrolelist  