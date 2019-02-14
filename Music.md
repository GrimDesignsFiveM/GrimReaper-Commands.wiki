### .play
If no parameters are specified, acts as .next 1 command. If you specify a song number, it will jump to that song. If you specify a search query, acts as a .q command

>USAGE
* .play
* .play 5
* .play Dream Of Venice

***

### .queue
Queue a song using keywords or a link. Bot will join your voice channel. You must be in a voice channel.

>USAGE
* .q Dream Of Venice

***

### .queuenext
Works the same as .queue command, except it enqueues the new song after the current one. You must be in a voice channel.

>USAGE
* .qn Dream Of Venice

***

### .queuesearch
Search for top 5 youtube song result using keywords, and type the index of the song to play that song. Bot will join your voice channel. You must be in a voice channel.

>USAGE
* .qs Dream Of Venice

***

### .listqueue
Lists 10 currently queued songs per page. Default page is 1.

>USAGE
* .lq
* .lq 2

***

### .next
Goes to the next song in the queue. You have to be in the same voice channel as the bot. You can skip multiple songs, but in that case songs will not be requeued if .rcs or .rpl is enabled.

>USAGE
* .n
* .n 5

***

### .stop
Stops the music and preserves the current song index. Stays in the channel.

>USAGE
* .s

***

### .autodisconnect
Toggles whether the bot should disconnect from the voice channel once it's done playing all of the songs.

>USAGE
* .autodc

***

### .destroy
Completely stops the music and unbinds the bot from the channel. **(may cause weird behaviour)**

>USAGE
* .d

***

### .pause
Pauses or Unpauses the song.

>USAGE
* .p

***

### .volume
Sets the music playback volume (0-100%)

>USAGE
* .vol 50

***

### .defvol
Sets the default music volume when music playback is started (0-100). Persists through restarts.

>USAGE
* .dv 80

***

### .songremove
Remove a song by its # in the queue, or 'all' to remove all songs from the queue and reset the song index.

>USAGE
* .srm 5

***

### .playlists
Lists all playlists. Paginated, 20 per page.

>USAGE
* .pls 1

***

### .deleteplaylist
Deletes a saved playlist using its id. Works only if you made it or if you are the bot owner.

>USAGE
* .delpls 5

***

### .playlistshow
Lists all songs in a playlist spepcified by its id. Paginated, 20 per page.

>USAGE
* .plshow 1

***

### .save
Saves a playlist under a certain name. Playlist name must be no longer than 20 characters and must not contain dashes.

>USAGE
* .save classical1

***

.load
Loads a saved playlist using its ID. Use .pls to list all saved playlists and .save to save new ones.

>USAGE
* .load 5

***

### .fairplay
Toggles fairplay. While enabled, the bot will prioritize songs from users who didn't have their song recently played instead of the song's position in the queue.

>USAGE
* .fp

***

### .songautodelete
Toggles whether the song should be automatically removed from the music queue when it finishes playing.

>USAGE
* .sad

*** 

### .soundcloudqueue **(COMING SOON)**
Queue a soundcloud song using keywords. Bot will join your voice channel. You must be in a voice channel.

>USAGE
* .sq Dream Of Venice

***

.soundcloudpl **(COMING SOON)**
Queue a Soundcloud playlist using a link.

>USAGE
* .scpl soundcloudseturl 

***

### .nowplaying
Shows the song that the bot is currently playing.

>USAGE
* .np

***

### .shuffle
Shuffles the current playlist.

>USAGE
* .plsh

***

### .playlist
Queues up to 500 songs from a youtube playlist specified by a link, or keywords.

>USAGE
* .pl <youtube_playlist_link>

***

### .radio
Queues a radio stream from a link. It can be a direct mp3 radio stream, .m3u, .pls .asx or .xspf (Usage Video: https://streamable.com/al54)

>USAGE
* .ra radio link here

***

### .local
Queues a local file by specifying a full path.


>REQUIRES
* BOT OWNER ONLY

>USAGE
* .lo C:/music/mysong.mp3

***

### .localplaylst
Queues all songs from a directory.


>REQUIRES
* BOT OWNER ONLY

>USAGE
* .lopl C:/music/classical

***

### .move
Moves the bot to your voice channel. (works only if music is already playing)

>USAGE
* .mv

***

### .movesong
Moves a song from one position to another.

>USAGE
* .ms 5>3

***

### .setmaxqueue
Sets a maximum queue size. Specify no parameters to have no limit.

>USAGE
* .smq 50
* .smq

***

### .setmaxplaytime
Sets a maximum number of seconds (>14) a song can run before being skipped automatically. Set 0 to have no limit.

>USAGE
* .smp 0
* .smp 270

***

### .reptcursong
Toggles repeat of current song.

>USAGE
* .rcs

***

### .rpeatplaylst
Toggles repeat of all songs in the queue (every song that finishes is added to the end of the queue).

>USAGE
* .rpl

***

### .autoplay
Toggles autoplay - When the song is finished, automatically queue a related Youtube song. 
(Works only for Youtube songs and when queue is empty)

>USAGE
* .ap

*** 

### .setmusicchannel
Sets the current channel as the default music output channel. This will output playing, finished, paused and removed songs to that channel instead of the channel where the first song was queued in.

>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .smch

***

### .unsetmusicchannel
Bot will output playing, finished, paused and removed songs to the channel where the first song was queued in.


>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .unsetmusicchannel #channelname