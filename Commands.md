# Stxphbot Commands

The following commands can be used by any user on PlugDJ.

__It is highly recommended one downloads [RCS](https://rcs.radiant.dj/). It not only greatly expands the functionality of the site, but will also allow the bot to format command output in a more visually appealing way.__

### Calling Commands

One can call a command by prefixing the command name with a `.` character.
Command names are case-insensitive, so `.COmmANDs` and `.Commands` would be treated the same.
Commands also have different aliases they can go by, so one can use a commands alias to achieve the same result.

### Argument Syntax

Arguments are shown as `<commandName>`.

Optional arguments are shown as `[optionalArgumentHere]`

Arguments ending with `...` can take multiple values. 
For example the command `.RCS [users...]` can take multiple usernames the bot should @.

Arguments with default values are shown as `[defaultArgument=defaultValue]`

## Quick Navigation

[Commands](#commands)   
[Currency](#currency)   
[Delay](#delay)   
[Discord](#discord)   
[HelpImNew](#helpimnew)   
[LeaderboardMostGrabbed](#leaderboardmostgrabbed)   
[LeaderboardMostLiked](#leaderboardmostliked)   
[LeaderboardPoints](#leaderboardpoints)   
[LeaderboardTotalGrabs](#leaderboardtotalgrabs)   
[LeaderboardTotalLikes](#leaderboardtotallikes)   
[MrTLexify](#mrtlexify)   
[MyMostGrabbed](#mymostgrabbed)   
[MyMostLiked](#mymostliked)   
[MyPoints](#mypoints)   
[MyStats](#mystats)   
[MyTotalGrabs](#mytotalgrabs)   
[MyTotalLikes](#mytotallikes)   
[NextStream](#nextstream)   
[NextUpdate](#nextupdate)   
[RCS](#rcs)   
[Roll](#roll)   
[WaitListPosition](#waitlistposition)   
[WhatsBlackListed](#whatsblacklisted)   
[YouTube](#youtube)   

## Commands

### Commands 

_Aliases: [Commands, cm]_

Usage: `.Commands [taggedUsers...]`

Lists all commands that normal users can call. Note that this does not mean all of the commands _arguments_ may be used by normal users.

##### Examples:

`.commands` - Lists availiable commands and tags the calling user.

`.commands @user1 @user2` - List avaliable commands and tags _user1_ and _user2_ instead of the caller.


### Currency

_Aliases: [Currency, Points]_

Usage: `.Currency [taggedUsers...]`

Describes the currency that room users, how one can earn it, and what one can do with it.

##### Examples

`.Currency` - Shows currency information and tags the calling user.

`.Currency @user1 @user2` - Shows currency information and tags _user1_ and _user2_ instead of the caller.


### Delay

_Aliases: [Delay]_

Usage: `.Delay <amount>`

Moves the user back in the waitlist `<amount>` spots. The user must be in the waitlist for the command to work. If one would delay an amount that would cause them to be positioned at a spot greater than the current waitlist size, the user will be placed at the end. In the case the user specifies zero for `<amount>`, or if they are already at the end of the waitlist, nothing will happen. __When one successfully calls this command they will not be able to delay again for 60 minutes__. If one tries to delay when the command is still on cooldown, the amount of time until the user can successfully delay again will be displayed.

##### Examples

`.Delay 5` - Delays the user five spots assuming there is that many users behind them.

`.Delay 0` - Since one can't delay zero spots, this can be used to check how long one has until they can delay again, without delaying if they can.


### Discord

_Aliases: [Discord]_

Usage: `.Discord [taggedUsers...]`

Displays the link of the discord server that a majority of members in _The YCMA_ use.

##### Examples

`.Discord` - Displays the link of the discord server and tags the calling user.

`.Discord @user1 @user2` - Displays the link of the discord server and tags _user1_ and _user2_ instead of the caller.


### HelpImNew

_Aliases: [HelpImNew, HIN, Help]_

Usage: `.HelpImNew [taggedUsers...]`

Displays links and various information that new users to PlugDJ or _The YMCA_ may find helpful. This includes links for navigating PlugDJs UI, the rules for _The YMCA_, and a recommendation to install [RCS](https://rcs.radiant.dj/).

##### Examples

`.HelpImNew` - Displays information for new users and tags the calling user.

`.HelpImNew @user1 @user2` - Displays information for new users and tags _user1_ and _user2_ instead of the caller.


### LeaderboardMostGrabbed

_Aliases: [LeaderboardMostGrabbed, LMG]_

Usage: `.LeaderboardMostGrabbed [taggedUsers...]`

Lists the top three users in descending order who hold the record for an individual songs having the most grabs during a single play.
It is highly recommended one plays a song on stream for a chance to get on this leaderboard.

##### Examples

`.LeaderboardMostGrabbed` - Displays the most grabbed leaderboard and tags the calling user.

`.LeaderboardMostGrabbed @user1 @user2` - Displays the most grabbed leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardMostLiked

_Aliases: [LeaderboardMostLiked, LML]_

Usage: `.LeaderboardMostLiked [taggedUsers...]`

Lists the top three users in descending order who hold the record for an individual songs having the most likes during a single play.
It is highly recommended one plays a song on stream in for a chance to get on this leaderboard.

##### Examples

`.LeaderboardMostLiked` - Displays the most liked leaderboard and tags the calling user.

`.LeaderboardMostLiked @user1 @user2` - Displays the most liked leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardPoints

_Aliases: [LeaderboardPoints, LP, LeaderboardCurrency, LC]_

Usage: `.LeaderboardPoints [taggedUsers...]`

Lists the top three users in descending order who currently hold the most points in _The YMCA_

##### Examples

`.LeaderboardPoints` - Displays the points leaderboard and tags the calling user.

`.LeaderboardPoints @user1 @user2` - Displays the points leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardTotalGrabs

_Aliases: [LeaderboardTotalGrabs, LTG]_

Usage: `.LeaderboardTotalGrabs [taggedUsers...]`

Lists the top three users in descending order who hold the record for the most cumulative amount of grabs over all their played songs.

##### Examples

`.LeaderboardTotalGrabs` - Displays the total grabs leaderboard and tags the calling user.

`.LeaderboardTotalGrabs @user1 @user2` - Displays the total grabs leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardTotalLikes

_Aliases: [LeaderboardTotalLikes, LTL]_

Usage: `.LeaderboardTotalLikes [taggedUsers...]`

Lists the top three users in descending order who hold the record for the most cumulative amount of likes over all their played songs.

##### Examples

`.LeaderboardTotalLikes` - Displays the total likes leaderboard and tags the calling user.

`.LeaderboardTotalLikes @user1 @user2` - Displays the total likes leaderboard and tags _user1_ and _user2_ instead of the caller.


### MrTLexify

_Aliases: [MrTLexify, LexInfo]_

Usage: `.MrTLexify [taggedUsers...]`

Displays links to MrTLexify's various social media platforms, including Twitch, Twitter, and his two youtube channels.

##### Examples

`.MrTLexify` - Displays Lex's links and tags the calling user.

`.MrTLexify @user1 @user2` - Displays Lex's links and tags _user1_ and _user2_ instead of the caller.


### MyMostGrabbed

_Aliases: [MyMostGrabbed, MMG]_

Usage: `.MyMostGrabbed`

Displays the maximum number of grabs the user has had at once, as well as the song they played at the time. 
The bot will notify the user if they have not played a song before to display as their most grabbed.

##### Examples

`.MyMostGrabbed` - Displays the callers most grabbed song and tags them.


### MyMostLiked

_Aliases: [MyMostLiked, MML]_

Usage: `.MyMostLiked`

Displays the maximum number of likes the user has had at once, as well as the song they played at the time. 
The bot will notify the user if they have not played a song before to display as their most liked.

##### Examples

`.MyMostLiked` - Displays the callers most liked song and tags them.


### MyPoints

_Aliases: [MyPoints, MP, MyCurrency, MC]_

Usage: `.MyPoints`

Displays the number of points the user currently has.

##### Examples

`.MyPoints` - Displays the callers current points and tags them.


### MyStats

_Aliases: [MyStats, MS]_

Usage: `.MyStats`

Displays a summary of the users stats. This includes their current points, total grabs, most grabbed amount, total likes, and most liked amount.

##### Examples

`.MyStats` - Displays a summary of the users stats and tags them.


### MyTotalGrabs

_Aliases: [MyTotalGrabs, MTG]_

Usage: `.MyTotalGrabs`

Displays the total number of grabs the user has had.

##### Examples

`.MyTotalGrabs` - Displays the callers total grabs and tags them.


### MyTotalLikes

_Aliases: [MyTotalLikes, MTL]_

Usage: `.MyTotalLikes`

Displays the total number of likes the user has had.

##### Examples

`.MyTotalLikes` - Displays the callers total likes and tags them.


### NextStream

_Aliases: [NextStream, NS]_

Usage: `.NextStream [taggedUsers...]`

Displays when the next MrTLexify stream will occur if it is known. Note that this command may not always be 100% up to date with the latest information.

##### Examples

`.NextStream` - Displays when the next stream will occur and tags the calling user.

`.NextStream @user1 @user2` - Displays when the next stream will occur and tags _user1_ and _user2_ instead of the caller.


### RCS

_Aliases: [RCS]_

Usage: `.RCS [taggedUsers...]`

Displays the link to download (RCS)[https://rcs.radiant.dj/].

##### Examples

`.RCS` - Displays the link to RCS and tags the calling user.

`.RCS @user1 @user2` - Displays the link to RCS and tags _user1_ and _user2_ instead of the caller.


### Roll

_Aliases: [Roll]_

Usage: `.Roll [taggedUsers...]`

Displays a random number between 1 and 6.

##### Examples

`.Roll` - Displays a number and tags the calling user.

`.Roll @user1 @user2` - Displays a number and tags _user1_ and _user2_ instead of the caller.


### WaitListPosition

_Aliases: [WaitListPosition, WLP, QueuePosition, QP]_

Usage: `.WaitListPosition`

Diplays the users current position in the waitlist, and a rough estimate of long it will be until the current user can DJ.

##### Examples

`.WaitListPosition` - Displays ones waitlist position and tags the calling user.


### WhatsBlackListed

_Aliases: [WhatsBlackListed, WBL]_

Usage: `.WhatsBlackListed [taggedUsers...]`

Displays a link to a list songs that are currently blacklisted. Note the list may not be 100% up to date.

##### Examples

`.WhatsBlackListed` - Displays the blacklist link and tags the calling user.

`.WhatsBlackListed @user1 @user2` - Displays the blacklist link and tags _user1_ and _user2_ instead of the caller.


### YouTube

_Aliases: [YouTube, YT]_

Usage: `.YouTube [taggedUsers...]`

Displays links to videos that solve common issues relating to adding / playing Youtube videos on PlugDJ. 
This includes videos for creating a Youtube API, changing an API, and for fixing an API.

##### Examples

`.YouTube` - Displays the Youtubefix links and tags the calling user.

`.YouTube @user1 @user2` - Displays the Youtube fix links and tags _user1_ and _user2_ instead of the caller.
