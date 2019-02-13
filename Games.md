### .choose
Chooses a thing from a list of things

>USAGE
* .choose Get up;Sleep;Sleep more

***

### .8ball
Ask the 8ball a yes/no question.

>USAGE
* .8ball Is b1nzy a nice guy?

***

### .rategirl
Use the universal hot-crazy wife zone matrix to determine the girl's worth. It is everything young men need to know about women. At any moment in time, any woman you have previously located on this chart can vanish from that location and appear anywhere else on the chart.

>USAGE
* .rategirl @SomeGurl

***

### .linux
Prints a customizable Linux interjection

>USAGE
* .linux Spyware Windows

***

### .acrophobia
Starts an Acrophobia game.

>OPTIONS
* --submission-time (-s) Time after which the submissions are closed and voting starts.
* --vote-time (-v) Time after which the voting is closed and the winner is declared.

>USAGE
* .acro
* .acro -s 30

***

### .cleverbot (COMING SOON)
Toggles cleverbot session. When enabled, the bot will reply to messages starting with bot mention in the server. Custom reactions starting with %mention% won't work if cleverbot is enabled.

>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .cleverbot

***

### .hangmanlist
Shows a list of hangman term types.

>USAGE
* .hangmanlist

***

### .hangman
Starts a game of hangman in the channel. Use .hangmanlist to see a list of available term types. Defaults to 'all'.

>USAGE
* .hangman
* .hangman movies

***

### .hangmanstop
Stops the active hangman game on this channel if it exists.

>USAGE
* .hangmanstop

***

### .nunchi
Creates or joins an existing nunchi game. Users have to count up by 1 from the starting number shown by the bot. If someone makes a mistake (types an incorrect number, or repeats the same number) they are out of the game and a new round starts without them. Minimum 3 users required.

>USAGE
* .nunchi

***

### .pick
Picks the currency planted in this channel. If the plant has a password, you need to specify it.

>USAGE
* .pick
* .pick passwd

***

### .plant
Spend an amount of currency to plant it in this channel. Default is 1. You can specify the password after the amount. Password has to be alphanumeric and it will be trimmed down to 10 characters if it's longer.

>USAGE
* .plant 5
* .plant 10 meow

***

### .gencurrency
Toggles currency generation on this channel. Every posted message will have chance to spawn currency. Chance is specified by the Bot Owner. (default is 2%)

>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .gc

***

### .gencurlist
Shows the list of server and channel ids where gc is enabled. Paginated with 9 per page.

>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION 
* **BOT OWNER ONLY**

>USAGE
* .gclist

***

### .poll
Creates a public poll which requires users to type a number of the voting option in the channel command is ran in.

>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .ppoll Question?;Answer1;Answ 2;A_3

***

### .pollstats
Shows the poll results without stopping the poll on this server.

>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .pollstats

***

### .pollend
Stops active poll on this server and prints the results in this channel.

>REQUIRES
* MANAGE MESSAGES SERVER PERMISSION

>USAGE
* .pollend

***

### .typestart
Starts a typing contest.

>OPTIONS
* --start-time (-s) How long does it take for the race to start. Default 5.

>USAGE
* .typestart

***

### .typestop
Stops a typing contest on the current channel.

>USAGE
* .typestop

***

### .typeadd
Adds a new article to the typing contest.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .typeadd wordswords

***

### .typelist
Lists added typing articles with their IDs. 15 per page.

>USAGE
* .typelist
* .typelist 3

***

### .typedel
Deletes a typing article given the ID.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .typedel 3

***

### .tictactoe
Starts a game of tic tac toe. Another user must run the command in the same channel in order to accept the challenge. Use numbers 1-9 to play.

>OPTIONS
* --turn-timer (-t) Turn time in seconds. Default 15.

>USAGE
* .ttt

***

### .trivia
Starts a game of trivia. You can add nohint to prevent hints. First player to get to 10 points wins by default. You can specify a different number. 30 seconds per question.

>OPTIONS
* --pokemon (-p) Whether it's 'Who's that pokemon?' trivia.
* --nohint Don't show any hints.
* --win-req (-w) Winning requirement. Set 0 for an infinite game. Default 10.
* --question-timer (-q) How long until the question ends. Default 30.
* --timeout (-t) Number of questions of inactivity in order stop. Set 0 for never. Default 10.

>USAGE
* .t
* .t --timeout 5 -p -w 3 -q 10

***

### .tl
Shows a current trivia leaderboard.

>USAGE
* .tl

***

### .tq
Quits current trivia after current question.

>USAGE
* .tq
***
