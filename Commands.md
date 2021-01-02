# Stxphbot Commands

The following commands can be used by any user on PlugDJ.

__It is highly recommended one downloads [RCS](https://rcs.radiant.dj/). It not only greatly expands the functionality of the site, but will also allow the bot to format command output in a more visually appealing way.__

### Calling Commands

One can call a command by prefixing the command name with a `.` character.
Command names are case-insensitive, so `.COmmANDs` and `.Commands` would be treated the same.
Commands also have different aliases they can go by, so one can use a commands alias to achieve the same result.

### Argument Syntax

Arguments are shown as `<commandName>`.

Optional arguments are shown as `[<optionalArgumentHere>]`

Arguments ending with `...` can take multiple values. 
For example the command `.RCS [<users...>]` can take multiple usernames the bot should @.

Arguments with default values are shown as `[<defaultArgument=defaultValue>]`

Arguments that can take multiple variations of a value are show as `<possibility1>|<possibility2>`

## Quick Navigation
 
[8ball](#8ball)     
[AfkKickTime](#afkkicktime)     
[Commands](#commands)   
[Currency](#currency)   
[Delay](#delay)   
[Discord](#discord)   
[Emotes](#emotes)   
[FAQ](#faq)   
[Gang](#gang)   
[HelpImNew](#helpimnew)   
[LastSeen](#lastseen)   
[LeaderboardCompetitionWins](#leaderboardcompetitionwins)   
[LeaderboardMostGrabbed](#leaderboardmostgrabbed)   
[LeaderboardMostLiked](#leaderboardmostliked)   
[LeaderboardPoints](#leaderboardpoints)   
[LeaderboardSongsPlayed](#leaderboardsongsplayed)   
[LeaderboardTotalGrabs](#leaderboardtotalgrabs)   
[LeaderboardTotalLikes](#leaderboardtotallikes)   
[LeaderboardWeeklyCompetition](#leaderboardweeklycompetition)   
[MrTLexify](#mrtlexify)   
[MyCompetitionWins](#mycompetitionwins)   
[MyExtraSeconds](#myextraseconds)   
[MyMostGrabbed](#mymostgrabbed)   
[MyMostLiked](#mymostliked)   
[MyPoints](#mypoints)   
[MySongsPlayed](#mysongsplayed)   
[MyStats](#mystats)   
[MyTotalGrabs](#mytotalgrabs)   
[MyTotalLikes](#mytotallikes)   
[MyWeeklyCompetitionScore](#myweeklycompetitionscore)   
[NextStream](#nextstream)   
[RCS](#rcs)   
[Roll](#roll)   
[Rules](#rules)   
[SongCooldownTime](#songcooldowntime)   
[SongInfo](#songinfo)   
[TransactionCommands](#transactioncommands)   
[Version](#version)  
[WaitListPosition](#waitlistposition)   
[WhatsBlackListed](#whatsblacklisted)   
[WhatsWhiteListed](#whatswhitelisted)   
[WhatsWhitelistRejected](#whatswhitelistrejected)   
[WhitelistHelp](#whitelisthelp)   
[WhitelistRequest](#whitelistrequest)   
[YouTube](#youtube)   

## Global Commands

### 8ball

_Aliases: [8ball]_

Usage: `.8ball <Question...>

Gives one of the 20 responses an 8 ball has to a given question.
A message asking for a question will be given if a question was not provided. 

##### Examples

`.8ball Will it rain today?` - Gives a response and tags the calling user.


### AfkKickTime

__Aliases__: [_AfkKickTime, AKT, AFK, AfkTime, AT_]

__Usage__: `.AfkKickTime [<taggedUsers...>]`

Displays the maximum duration a user can be afk for.
If afk kicking has been disabled, a message will be displayed stating as such instead of the maximum duration. 

##### Examples

`.AfkKickTime` - Displays the maximum afk duration and tags the calling user.

`.AfkKickTime @user1 @user2` - Displays the maximum afk duration and tags _user1_ and _user2_ instead of the caller.


### Commands 

__Aliases__: [_Commands, cmds, cm_]

__Usage__: `.Commands [<taggedUsers...>]`

Lists all commands that normal users can call. Note that this does not mean all of the commands _arguments_ may be used by normal users.

##### Examples:

`.commands` - Lists availiable commands and tags the calling user.

`.commands @user1 @user2` - List avaliable commands and tags _user1_ and _user2_ instead of the caller.


### Currency

__Aliases__: [_Currency, Points_]

__Usage__: `.Currency [<taggedUsers...>]`

Describes the currency that room users, how one can earn it, and what one can do with it.

##### Examples

`.Currency` - Shows currency information and tags the calling user.

`.Currency @user1 @user2` - Shows currency information and tags _user1_ and _user2_ instead of the caller.


### Delay

__Aliases__: [_Delay_]

__Usage__: `.Delay <amount>`

Moves the user back in the waitlist `<amount>` spots. The user must be in the waitlist for the command to work. If one would delay an amount that would cause them to be positioned at a spot greater than the current waitlist size, the user will be placed at the end. In the case the user specifies zero for `<amount>`, or if they are already at the end of the waitlist, nothing will happen. __When one successfully calls this command they will not be able to delay again for 60 minutes__. If one tries to delay when the command is still on cooldown, the amount of time until the user can successfully delay again will be displayed.

##### Examples

`.Delay 5` - Delays the user five spots assuming there is that many users behind them.

`.Delay 0` - Since one can't delay zero spots, this can be used to check how long one has until they can delay again, without delaying if they can.


### Discord

__Aliases__: [_Discord_]

__Usage__: `.Discord [<taggedUsers...>]`

Displays the link of the discord server that a majority of members in _The YCMA_ use.

##### Examples

`.Discord` - Displays the link of the discord server and tags the calling user.

`.Discord @user1 @user2` - Displays the link of the discord server and tags _user1_ and _user2_ instead of the caller.


### Emotes

_Aliases: [Emotes]_

Usage: `.Emotes [<taggedUsers...>]`

Displays a link to all RCS emotes, as well as a link to all the custom room emotes.

##### Examples

`.Emotes` - Displays links to all emotes and tags the calling user.

`.Emotes @user1 @user2` - Displays links to all emotes and tags _user1_ and _user2_ instead of the caller.


### FAQ

__Aliases__: [_FAQ_]

__Usage__: `.FAQ [<taggedUsers...>]`

Displays a link to [the FAQs.](Commands#FAQ)

##### Examples

`.FAQ` - Links answers to FAQs and tags the calling user.

`.FAQ @user1 @user2` - Lists FAQs and tags _user1_ and _user2_ instead of the caller.


### Gang

__Aliases__: [_Gang_]

__Usage__: `.Gang`

Are you a member of Jellyfish Gang? Only the coolest people are...

##### Examples:

`.Gang` - States one's affiliation with the Jellyfish Gang.


### HelpImNew

__Aliases__: [_HelpImNew, HIN, Help, H_]

__Usage__: `.HelpImNew [<taggedUsers...>]`

Displays links and various information that new users to PlugDJ or _The YMCA_ may find helpful. This includes links for navigating PlugDJs UI, the rules for _The YMCA_, and a recommendation to install [RCS](https://rcs.radiant.dj/).

##### Examples

`.HelpImNew` - Displays information for new users and tags the calling user.

`.HelpImNew @user1 @user2` - Displays information for new users and tags _user1_ and _user2_ instead of the caller.


### LastSeen

_Aliases: [LastSeen]_

Usage: `.LastSeen <Username>|<UserID>`

Gets the duration since a user was last seen doing a non afk action. These actions include joining the room, leaving the
room, or talking in chat. In the case a user has never been seen in this room, the message 
`That user does not exist or has never joined this room.` will be displayed instead.

##### Examples

`.LastSeen @user1` - Gets the duration since a user was last seen given a username.

`.LastSeen user1` - Gets the duration since a user was last seen given a username.

`.LastSeen 123456` - Gets the duration since a user was last seen given an id.


### LeaderboardCompetitionWins

_Aliases: [LeaderboardCompetitionWins, LCW, LeaderboardWins, LW]_

Usage: `.LeaderboardCompetitionWins [<taggedUsers...>]`

Lists the top five users in descending order who hold the record for the most amount of weekly competition wins.

##### Examples

`.LeaderboardCompetitionWins` - Displays the competition wins leaderboard and tags the calling user.

`.LeaderboardCompetitionWins @user1 @user2` - Displays the competition wins leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardMostGrabbed

__Aliases__: [_LeaderboardMostGrabbed, LMG_]

__Usage__: `.LeaderboardMostGrabbed [<taggedUsers...>]`

Lists the top five users in descending order who hold the record for an individual songs having the most grabs during a single play.
It is highly recommended one plays a song on stream for a chance to get on this leaderboard.

##### Examples

`.LeaderboardMostGrabbed` - Displays the most grabbed leaderboard and tags the calling user.

`.LeaderboardMostGrabbed @user1 @user2` - Displays the most grabbed leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardMostLiked

__Aliases__: [_LeaderboardMostLiked, LML_]

__Usage__: `.LeaderboardMostLiked [<taggedUsers...>]`

Lists the top five users in descending order who hold the record for an individual songs having the most likes during a single play.
It is highly recommended one plays a song on stream in for a chance to get on this leaderboard.

##### Examples

`.LeaderboardMostLiked` - Displays the most liked leaderboard and tags the calling user.

`.LeaderboardMostLiked @user1 @user2` - Displays the most liked leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardPoints

__Aliases__: [_LeaderboardPoints, LP, LeaderboardCurrency, LC_]

__Usage__: `.LeaderboardPoints [<taggedUsers...>]`

Lists the top five users in descending order who currently hold the most points in _The YMCA_

##### Examples

`.LeaderboardPoints` - Displays the points leaderboard and tags the calling user.

`.LeaderboardPoints @user1 @user2` - Displays the points leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardSongsPlayed

__Aliases__: [_LeaderboardSongsPlayed, LSP_]

__Usage__: `.LeaderboardSongsPlayed [<taggedUsers...>]`

Lists the top five users in descending order who currently hold the most songs played in _The YMCA_

##### Examples

`.LeaderboardSongsPlayed` - Displays the songs played leaderboard and tags the calling user.

`.LeaderboardSongsPlayed @user1 @user2` - Displays the songs played leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardTotalGrabs

__Aliases__: [_LeaderboardTotalGrabs, LTG_]

__Usage__: `.LeaderboardTotalGrabs [<taggedUsers...>]`

Lists the top five users in descending order who hold the record for the most cumulative amount of grabs over all their played songs.

##### Examples

`.LeaderboardTotalGrabs` - Displays the total grabs leaderboard and tags the calling user.

`.LeaderboardTotalGrabs @user1 @user2` - Displays the total grabs leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardTotalLikes

__Aliases__: [_LeaderboardTotalLikes, LTL_]

__Usage__: `.LeaderboardTotalLikes [<taggedUsers...>]`

Lists the top five users in descending order who hold the record for the most cumulative amount of likes over all their played songs.

##### Examples

`.LeaderboardTotalLikes` - Displays the total likes leaderboard and tags the calling user.

`.LeaderboardTotalLikes @user1 @user2` - Displays the total likes leaderboard and tags _user1_ and _user2_ instead of the caller.


### LeaderboardWeeklyCompetition

_Aliases: [LeaderboardWeeklyCompetition]_

Usage: `.LeaderboardWeeklyCompetition [<taggedUsers...>]`

Lists the top three users in descending order who have the highest score for the weekly competition.
The time remaining in the weekly competition is displayed as well.

##### Examples

`.LeaderboardWeeklyCompetition` - Displays the leaderboard for the weekly competition and tags the calling user.

`.LeaderboardWeeklyCompetition @user1 @user2` - Displays the leaderboard for the weekly competition and tags _user1_ and _user2_ instead of the caller.


### MaxSongLength

__Aliases__: [_MaxSongLength, MSL_]

__Usage__: `.MaxSongLength [<taggedUsers...>]`

Displays the current maximum song length. This is usually seven minutes.

##### Examples

`.MaxSongLength` - Displays the max song length and tags the calling user.

`.MaxSongLength @user1 @user2` - Displays the max song length and tags _user1_ and _user2_ instead of the caller.


### MrTLexify

__Aliases__: [_MrTLexify, LexInfo_]

__Usage__: `.MrTLexify [<taggedUsers...>]`

Displays links to MrTLexify's various social media platforms, including Twitch, Twitter, and his two youtube channels.

##### Examples

`.MrTLexify` - Displays Lex's links and tags the calling user.

`.MrTLexify @user1 @user2` - Displays Lex's links and tags _user1_ and _user2_ instead of the caller.


### MyCompetitionWins

_Aliases: [MyCompetitionWins, MCW]_

Usage: `.MyCompetitionWins`

Displays the callers competition wins, as well as their rank on the leaderboard.
The user who the caller is trailing is displayed, as well as how far ahead in competition wins they are.

##### Examples

`.MyCompetitionWins` - Displays the callers competition wins  and tags the calling user.


### MyExtraSeconds

_Aliases: [MyExtraSeconds, MES]_

Usage: `.MyExtraSeconds`

Displays the extra seconds one has for song plays. These can be used to play over the maximum song length, up to a maximum
of 5 minutes over the normal length. See `BuyExtraSeconds` for information on how to acquire extra seconds.

##### Examples

`.MyExtraSeconds` - Displays ones extra seconds and tags the calling user.


### MyMostGrabbed

__Aliases__: [_MyMostGrabbed, MMG_]

__Usage__: `.MyMostGrabbed`

Displays the maximum number of grabs the user has had at once, as well as the song they played at the time. 
The user who the caller is trailing is displayed, as well as how far ahead their most grabbed song is.
The bot will notify the user if they have not played a song before to display as their most grabbed.

##### Examples

`.MyMostGrabbed` - Displays the callers most grabbed song and tags them.


### MyMostLiked

__Aliases__: [_MyMostLiked, MML_]

__Usage__: `.MyMostLiked`

Displays the maximum number of likes the user has had at once, as well as the song they played at the time. 
The user who the caller is trailing is displayed, as well as how far ahead their most liked song is.
The bot will notify the user if they have not played a song before to display as their most liked.

##### Examples

`.MyMostLiked` - Displays the callers most liked song and tags them.


### MyPoints

__Aliases__: [_MyPoints, MP, MyCurrency, MC_]

__Usage__: `.MyPoints`

Displays the number of points the user currently has.
The user who the caller is trailing is displayed, as well as how far ahead in points they are.

##### Examples

`.MyPoints` - Displays the callers current points and tags them.


### MySongsPlayed

_Aliases: [MySongsPlayed, MSP]_

Usage: `.MySongsPlayed`

Displays the number of songs the user has played.
The user who the caller is trailing is displayed, as well as how far ahead in points they are.

##### Examples

`.MySongsPlayed` - Displays the callers total number of songs played and tags the calling user.


### MyStats

__Aliases__: [_MyStats, MS_]

__Usage__: `.MyStats`

Displays a summary of the users stats. This includes their competition wins, total grabs, most grabbed amount, total likes,
 most liked amount, current points, and total songs played.

##### Examples

`.MyStats` - Displays a summary of the users stats and tags them.


### MyTotalGrabs

__Aliases__: [_MyTotalGrabs, MTG_]

__Usage__: `.MyTotalGrabs`

Displays the total number of grabs the user has had.
The user who the caller is trailing is displayed, as well as how far ahead in grabs they are.

##### Examples

`.MyTotalGrabs` - Displays the callers total grabs and tags them.


### MyTotalLikes

__Aliases__: [_MyTotalLikes, MTL_]

__Usage__: `.MyTotalLikes`

Displays the total number of likes the user has had.
The user who the caller is trailing is displayed, as well as how far ahead in likes they are.

##### Examples

`.MyTotalLikes` - Displays the callers total likes and tags them.


### MyWeeklyCompetitionScore

_Aliases: [MyWeeklyCompetitionScore, MWCS, MyWeeklyScore, MWS]_

Usage: `.MyWeeklyCompetitionScore`

Displays the callers weekly competition score.
The user who the caller is trailing is displayed, as well as how far ahead in score they are.

##### Examples

`.MyWeeklyCompetitionScore` - Displays the callers current score and tags the calling user.


### NextStream

__Aliases__: [_NextStream, NS_]

__Usage__: `.NextStream [<taggedUsers...>]`

Displays when the next MrTLexify stream will occur if it is known.
If a time is found within the title, an ETA until that time will be displayed.
Note that this command may not always be 100% up to date with the latest information.


##### Examples

`.NextStream` - Displays when the next stream will occur and tags the calling user.

`.NextStream @user1 @user2` - Displays when the next stream will occur and tags _user1_ and _user2_ instead of the caller.


### RCS

__Aliases__: [_RCS_]

__Usage__: `.RCS [<taggedUsers...>]`

Displays the link to download (RCS)[https://rcs.radiant.dj/].

##### Examples

`.RCS` - Displays the link to RCS and tags the calling user.

`.RCS @user1 @user2` - Displays the link to RCS and tags _user1_ and _user2_ instead of the caller.


### Roll

__Aliases__: [_Roll_]

__Usage__: `.Roll [<UpperLimit=6>]`

Displays a random number between 1 and the upper limit. The upper limit can range from 1 to 1,000,000. 

##### Examples

`.Roll` - Displays a random number between 1 and 6.

`.Roll 1,000,000` - Displays a random number between 1 and 1,000,000.


### Rules

__Aliases__: [_Rules_]

__Usage__: `.Rules [<taggedUsers...>]`

Displays a link to [this page](Home#rules) which lists the rules.

##### Examples

`.Rules` - Displays a link to the rules and tags the calling user.

`.Rules @user1 @user2` - Displays a link to the rules and tags _user1_ and _user2_ instead of the caller.


### Roll

__Aliases__: [_Roll_]

__Usage__: `.Roll [<taggedUsers...>]`

Displays a random number between 1 and 6.

##### Examples

`.Roll` - Displays a number and tags the calling user.

`.Roll @user1 @user2` - Displays a number and tags _user1_ and _user2_ instead of the caller.


### SongCooldownTime

__Aliases__: [_SongCooldownTime, SCT_]

__Usage__: `.SongCooldownTime [<taggedUsers...>]`

Displays the duration that must pass in order to play a song again.
If song cooldowns have been disabled, a message will be displayed stating as such instead of the duration. 

##### Examples

`.SongCooldownTime` - Displays song cooldown information and tags the calling user.

`.SongCooldownTime @user1 @user2` - Displays song cooldown information and tags _user1_ and _user2_ instead of the caller.


### SongCheck

_Aliases: [SongCheck, SC]_

Usage: `.SongCheck <SongURL>|<SongID>`

Checks to see if the song can currently be played. In particular, this command checks if the song is available, blacklisted,
whitelisted (only matters when stream mode is active), over the max song length, is on cooldown, and is available in the
US, UK, and Canada. If a song is not good to play, this command will notify the caller of why.

##### Examples

`.SongCheck https://www.youtube.com/watch?v=dQw4w9WgXcQ` - Checks playability issues with a song and tags the calling user.

`.SongCheck dQw4w9WgXcQ` - Checks playability issues with a song given a song ID and tags the calling user.


### SongInfo

__Aliases__: [_SongInfo, SI_]

__Usage__: `.SongInfo [<taggedUsers...>]`

Displays information about the song currently playing, such as its id, when it was last played, who played it last, how many times it's been played, and who played it first.
Note that the first person to play a song only started being tracked in v1.2

##### Examples

`.SongInfo` - Displays information about the song currently playing and tags the calling user.

`.SongInfo @user1 @user2` - Displays information about the song currently playing and tags _user1_ and _user2_ instead of the caller.


### StreamerMode

__Aliases__: [_StreamerMode, SM_]

__Usage__: `.StreamerMode [<taggedUsers...>]`

Displays whether streamer mode is active. If streamer mode is active all songs not on the whitelist will be skipped.

##### Examples

`.StreamerMode` - Displays whether streamer mode is active.

`.StreamerMode @user1 @user2` - Displays whether streamer mode is active and tags _user1_ and _user2_ instead of the caller.


### TransactionCommands

_Aliases: [TransactionCommands, TCMDS, TCM]_

Usage: `.TransactionCommands [<taggedUsers...>]`

Displays a link to the transaction commands (commands that need points to be run) page.

##### Examples

`.TransactionCommands` - Displays a link to the transaction commands and tags the calling user.

`.TransactionCommands @user1 @user2` - Displays a link to the transaction commands and tags _user1_ and _user2_ instead of the caller.


### WaitListPosition

__Aliases__: [_WaitListPosition, WLP, QueuePosition, QP_]

__Usage__: `.WaitListPosition`

Diplays the users current position in the waitlist, and a rough estimate of long it will be until the current user can DJ.

##### Examples

`.WaitListPosition` - Displays ones waitlist position and tags the calling user.


### Version

__Aliases__: [_Version_]

__Usage__: `.Version [<taggedUsers...>]`

Displays the current version of the bot via `<major>.<minor>.<patch>` syntax. Displays link to the bots change log and future updates pages.

##### Examples

`.Version` - Shows bot version information and tags the calling user.

`.Version @user1 @user2` - Shows bot version information and tags _user1_ and _user2_ instead of the caller.


### WhatsBlackListed

__Aliases__: [_WhatsBlackListed, WBL_]

__Usage__: `.WhatsBlackListed [<taggedUsers...>]`

Displays a link to a list songs that are currently blacklisted. Note the list may not be 100% up to date.

##### Examples

`.WhatsBlackListed` - Displays the blacklist link and tags the calling user.

`.WhatsBlackListed @user1 @user2` - Displays the blacklist link and tags _user1_ and _user2_ instead of the caller.


### WhatsWhiteListed

_Aliases: [WhatsWhiteListed, WWL]_

Usage: `.WhatsWhiteListed [<taggedUsers...>]`

Displays a link to a list songs that are currently whitelisted. Note the list may not be 100% up to date.

##### Examples

`.WhatsWhiteListed` - Displays the whitelist and tags the calling user.

`.WhatsWhiteListed @user1 @user2` - Displays the whitelist and tags _user1_ and _user2_ instead of the caller.


### WhatsWhitelistRejected

_Aliases: [WhatsWhitelistRejected, WWLR, WWR, WhatsRejected, WR]_

Usage: `.WhatsWhitelistRejected [<taggedUsers...>]`

Displays a link to a list songs that are currently reject from the whitelist. Note the list may not be 100% up to date.

##### Examples

`.WhatsWhitelistRejected` - Displays the reject list and tags the calling user.

`.WhatsWhitelistRejected @user1 @user2` - Displays the reject list and tags _user1_ and _user2_ instead of the caller.


### WhitelistHelp

_Aliases: [WhitelistHelp]_

Usage: `.WhitelistHelp [<taggedUsers...>]`

Displays a link that displays information on the process for whitelisting a song to play on stream.

##### Examples

`.WhitelistHelp` - Links to information on the whitelist process and tags the calling user.

`.WhitelistHelp @user1 @user2` - Links to information on the whitelist process and tags _user1_ and _user2_ instead of the caller.


### WhitelistRequest

_Aliases: [WhitelistRequest, Request]_

Usage: `.WhitelistRequest <SongID>|<URL> [<AdditionalInfo>]`

Requests a song for a moderator to add to the whitelist. 
The `SongID` can be found for the current song by doing `.SongInfo`.
Alternatively, a URL that references a youtube or soundcloud song can be used.
The URLs with the format `youtu.be`, `youtube.com`, and `soundcloud.com` are accepted, others are not at this time.
The `AdditionalInfo` argument can be used to give added context to the reviewer about why you believe this song can be played on stream. 
 
##### Examples

`.WhitelistRequest 123456789` - Requests the song with the ID of `123456789` to be reviewed by a moderator. No additional info is given.

`.WhitelistRequest https://soundcloud.com/pierre_j/stevie-wonder-sir-duke-pierre-js-retouch` - Schedules a soundcloud song to be reviewed by a mod. No additional info is given.

`.WhitelistRequest https://www.youtube.com/watch?v=dQw4w9WgXcQ` - Schedules a youtube song to be reviewed by a mod. No additional info is given.

`.WhitelistRequest http://youtu.be/dQw4w9WgXcQ Author stated here <URL> that this was OK to play on stream` - Schedules a youtube song to be reviewed by a mod, with additional information.


### YouTube

__Aliases__: [_YouTube, YT_]

__Usage__: `.YouTube [<taggedUsers...>]`

Displays links to videos that solve common issues relating to adding / playing Youtube videos on PlugDJ. 
This includes videos for creating a Youtube API, changing an API, and for fixing an API.

##### Examples

`.YouTube` - Displays the Youtubefix links and tags the calling user.

`.YouTube @user1 @user2` - Displays the Youtube fix links and tags _user1_ and _user2_ instead of the caller.
