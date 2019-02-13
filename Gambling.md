### .economy
Breakdown of the current state of the bot's economy. Updates every 3 minutes.

>USAGE
* .economy

***

### .timely
Use to claim your 'timely' currency. Bot owner has to specify the amount and the period on how often you can claim your currency.

>USAGE
* .timely

***

### .timelyreset
Resets all user timeouts on .timely command.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .timelyreset

***

### .timelyset
Sets the 'timely' currency allowance amount for users. Second parameter is period in hours, default is 24 hours.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .timelyset 100
* .timelyset 50 12

***

### .raffle
Prints a name and ID of a random online user from the server, or from the online user in the specified role.

>USAGE
* .raffle
* .raffle RoleName

***

### .raffleany
Prints a name and ID of a random user from the server, or from the specified role.

>USAGE
* .raffleany
* .raffleany RoleName

***

### .$
Check how much currency a person has. (Defaults to yourself)

>USAGE
* .$
* .$ @SomeGuy

***

.curtrs
Shows your currency transactions on the specified page. Bot owner can see other people's transactions too.

>USAGE
* .curtrs 2
* .curtrs @SomeUser 2

***

### .give
Give someone a certain amount of currency. You can specify the reason after the mention.

>USAGE
* .give 1 @SomeGuy
* .give 5 @CootGurl Ur so pwetty

***

### .award
Awards someone a certain amount of currency. You can specify the reason after the Username. You can also specify a role name to award currency to all users in a role.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .award 100 @person
* .award 5 Role Of Gamblers

***

### .take
Takes a certain amount of currency from someone.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .take 1 @SomeGuy

***

### .rollduel
Challenge someone to a roll duel by specifying the amount and the user you wish to challenge as the parameters. To accept the challenge, just specify the name of the user who challenged you, without the amount.

>USAGE
* .rollduel 50 @SomeGuy
* .rollduel @Challenger

***

### .betroll
Bets a certain amount of currency and rolls a dice. Rolling over 66 yields x2 of your currency, over 90 - x4 and 100 x10.

>USAGE
* .br 5

***

### .leaderboard
Displays the bot's currency leaderboard.

>USAGE
* .lb

***

### .rps
Play a game of Rocket-Paperclip-Scissors with GrimBot. You can bet on it. Multiplier is the same as on betflip.

>USAGE
* .rps r 100
* .rps scissors

***

### .race
Starts a new animal race.

>USAGE
* --start-time (-s)
* .race

***

### .joinrace
Joins a new race. You can specify an amount of currency for betting (optional). You will get YourBet*(participants-1) back if you win.

>USAGE
* .jr
* .jr 5

***

### .blackjack
Start or join a blackjack game. You must specify the amount you're betting. Use .hit, .stand and .double commands to play. Game is played with 4 decks. Dealer hits on soft 17 and wins draws.

>USAGE
* .bj 50

***

### .hit
In the blackjack game, ask the dealer for an extra card.

>USAGE
* .hit

***

### .stand
Finish your turn in the blackjack game.

>USAGE
* .stand

***

### .double
In the blackjack game, double your bet in order to receive exactly one more card, and your turn ends.

>USAGE
* .double

***

### .connect4
Creates or joins an existing connect4 game. 2 players are required for the game. Objective of the game is to get 4 of your pieces next to each other in a vertical, horizontal or diagonal line. You can specify a bet when you create a game and only users who bet the same amount will be able to join your game.

>OPTIONS
* --turn-timer (-t) Turn time in seconds. It has to be between 5 and 60. Default 15.
* --bet (-b) Amount you bet. Default 0.

>USAGE
* .connect4

***

### .eventstart
Starts one of the events seen on public nadeko. Events: reaction, gamestatus

>OPTIONS
* --amount (-a) Amount of currency each user receives.
* --pot-size (-p) The maximum amount of currency that can be rewarded. 0 means no limit.
* --duration (-d) Number of hours the event should run for. Default 24.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .eventstart reaction
* .eventstart reaction -d 1 -a 50 --pot-size 1500

***

### .rafflecur
Starts or joins a currency raffle with a specified amount. Users who join the raffle will lose the amount of currency specified and add it to the pot. After 30 seconds, random winner will be selected who will receive the whole pot. There is also a mixed mode in which the users will be able to join the game with any amount of currency, and have their chances be proportional to the amount they've bet.

>USAGE
* .rafflecur 20
* .rafflecur mixed 15

***

### .roll
Rolls 0-100. If you supply a number X it rolls up to 30 normal dice. If you split 2 numbers with letter d (xdy) it will roll X dice from 1 to y. Y can be a letter 'F' if you want to roll fate dice instead of dnd.

>USAGE
* .roll
* .roll 7
* .roll 3d5
* .roll 5dF

***

### .rolluo
Rolls X normal dice (up to 30) unordered. If you split 2 numbers with letter d (xdy) it will roll X dice from 1 to y.

>USAGE
* .rolluo
* .rolluo 7
* .rolluo 3d5

***

### .nroll
Rolls in a given range. If you specify just one number instead of the range, it will role from 0 to that number.

>USAGE
* .nroll 5
* .nroll 5-15

***

### .draw
Draws a card from this server's deck. You can draw up to 10 cards by supplying a number of cards to draw.

>USAGE
* .draw
* .draw 5

***

### .drawnew
Draws a card from the NEW deck of cards. You can draw up to 10 cards by supplying a number of cards to draw.

>USAGE
* .drawnew
* .drawnew 5

***

### .deckshuffle
Reshuffles all cards back into the deck.

>USAGE
* .dsh

***

### .flip
Flips coin(s) - heads or tails, and shows an image.

>USAGE
* .flip
* .flip 3

***

### .betflip
Bet to guess will the result be heads or tails. Guessing awards you 1.95x the currency you've bet (rounded up). Multiplier can be changed by the bot owner.

>USAGE
* .bf 5 heads
* .bf 3 t

***

### .shop
Lists this server's administrators' shop. Paginated.

>USAGE
* .shop
* .shop 2

***

### .buy
Buys an item from the shop on a given index. If buying items, make sure that the bot can DM you.

>USAGE
* .buy 2

***

### .shopadd
Adds an item to the shop by specifying type price and name. Available types are role and list. 90% of currency from each purchase will be received by the user who added the item to the shop.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .shopadd role 1000 Rich

***

### .shoplistadd
Adds an item to the list of items for sale in the shop entry given the index. You usually want to run this command in the secret channel, so that the unique items are not leaked.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .shoplistadd 1 Uni-que-Steam-Key

***

### .shoprem
Removes an item from the shop by its ID.

>REQUIRES
* ADMINISTRATOR SERVER PERMISSION

>USAGE
* .shoprm 1

***

### .slotstats
Shows the total stats of the slot command for this bot's session.

> REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .slotstats

***

### .slottest
Tests to see how much slots payout for X number of plays.

>REQUIRES
* **BOT OWNER ONLY**

>USAGE
* .slottest 1000

***

### .slot
Play GrimBot slots. Max bet is 9999. 1.5 second cooldown per user.

>USAGE
.slot 5

***

### .waifureset
Resets your waifu stats, except current waifus.

>USAGE
.waifureset

***

### .claimwaifu
Claim a waifu for yourself by spending currency. You must spend at least 10% more than her current value unless she set 

>USAGE
* .affinity towards you.
* .claim 50 @Himesama

***

### .waifutransfer
Transfer the ownership of one of your waifus to another user. You must pay 10% of your waifu's value.

>USAGE
* .waifutransfer @ExWaifu @NewOwner

***

### .divorce
WAIFUCLAIMCOMMANDS
Releases your claim on a specific waifu. You will get some of the money you've spent back unless that waifu has an affinity towards you. 6 hours cooldown.

>USAGE
* .divorce @CheatingSloot

***

### .affinity
Sets your affinity towards someone you want to be claimed by. Setting affinity will reduce their .claim on you by 20%. Provide no parameters to clear your affinity. 30 minutes cooldown.

>USAGE
* .affinity @MyHusband
* .affinity

***

### .waifus
Shows top 9 waifus. You can specify another page to show other waifus.

>USAGE
* .waifus
* .waifulb 3

***

### .waifuinfo
Shows waifu stats for a target person. Defaults to you if no user is provided.

>USAGE
* .waifuinfo @MyCrush
* .waifuinfo

***

### .waifugift
Gift an item to someone. This will increase their waifu value by 50% of the gifted item's value if you are not their waifu, or 95% if you are. Provide no parameters to see a list of items that you can gift.

>USAGE
* .gifts
* .gift Rose @Himesama

***

### .wheeloffortune
Bets a certain amount of currency on the wheel of fortune. Wheel can stop on one of many different multipliers. Won amount is rounded down to the nearest whole number.

>USAGE
* .wheeloffortune