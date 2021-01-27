# Bot Version History

Note that the history only includes major and minor versions.
Patch versions will not be displayed.

## 1.6

### New Features

- Auto connect on DC
    - If a user disconnects and rejoins in under 5 minutes, they will be moved back to the spot they should have been at.
    - The bot emulates the spot the user should be at, so if a player disconnects at spot 5, someone in front delays behind them,
    another person in front leaves, and a song plays, they will rejoin at spot 2 instead.
    - If a user would have been up to DJ while they left, they will NOT get their spot back.
    - Moderator actions in chat have been made more compact to help deal with spam if many people DC.
- Milestones.
    - After reaching a certain number for a particular stat, an announcement from the bot is made, and one receives an eggplant reward.
    - Milestones behave multiplicatively, so if a milestone was 1000, it could also be passed at 2000, 3000, etc.
        - In the case one passes has multiple milestones simultaneously, the highest milestones reward will be received. 
        For example, if there was a 1000 and a 2500 milestone, at 5000 the 2500 reward would be received instead of the 1000 milestone reward.
    - Total Likes Milestones
        - 1000 - 10 point reward.
        - 2500 - 25 point reward.
        - 5000 - 50 point reward.
        - 10000 - 100 point reward.
        - 25000 - 175 point reward.
        - 50000 - 250 point reward.
    - Total Grabs Milestones
        - 100 - 10 point reward.
        - 250 - 25 point reward.
        - 500 - 50 point reward.
        - 1000 - 100 point reward.
        - 2500 - 175 point reward.
        - 5000 - 250 point reward.
    - Songs Played Milestones
        - 100 - 10 point reward.
        - 250 - 25 point reward.
        - 500 - 50 point reward.
        - 1000 - 100 point reward.
        - 2500 - 175 point reward.
        - 5000 - 250 point reward.
- Daily rewards.
    - `.ClaimDailyReward` allows one to claim a reward once per day.
        - Can get 3-5 points or 4-5 minutes worth of extra seconds.
        - Can only be claimed after one played a song that day.
    - This command keeps track of how many days in a row one has claimed the daily reward.
- Misc point changes
    - Every 1-2 hours 3 online users will be selected to get a point for simply being online.
    - Support has been added for auto roulette to give point rewards, although it is not enabled.
        - We will see how the economy looks to determine if / how many points should be given.
- Major improvements to internal tracking information.

##### Global Commands Added

`ClaimDailyReward` 

##### Staff Commands Added

None.

### Changes

- `.SongInfo` now takes an optional URL or ID to query information about a specific song.

##### Commands Changed

`.SongInfo`

## 1.5

### New Features

- Transaction commands.
    - `.Gift` can be used to gift others your points.
    - `.BuyPrimaryColor` can be used to request a change to ones regular chat color.
    - `.BuySecondaryColor` can be used to request a change to ones emote chat color.
    - `.BuyNameColor` can be used to request a change to ones name color. Must be a single color.
    - `.BuyPosition` can be used to buy a spot in the waitlist.
    - `.BuyExtraSeconds` can be used to purchase extra seconds to play songs over the max length.
        - `.MyExtraSeconds` can be used to see how many extra seconds one has.
    - `.BuyEmote` can be used to request a new personal emote.
    - `.BuyBadge` can be used to request a personal badge.
    - `.TransactionCommands` links to the documentation for all transaction commands.
- Weekly competition changes.
    - Leaderboard size increased from 3 to 5.
    - Rewards as now as follows:
        - 1st: 50 
        - 2nd: 20
        - 3rd: 15
        - 4th: 10
        - 5th: 5
- Songs will now be automatically skipped if they are blocked in the US, UK, or Canada
- Songs will also be skipped if they are unavailable, on either Soundcloud or Youtube.
- `.SongCheck` can be used to determine if a song is playable or not.
- Hints are now specific to whitelist help while stream mode is on.
- Welcome message is changed while stream mode is on.
- Managers can now be kicked for AFK
- 2 small EEs were added.
- 1 multi person EE was added.

##### Global Commands Added

`TransactionCommands` `MyExtraSeconds` `Gift` `BuyPrimaryColor` `BuySecondaryColor` 
`BuyPosition` `BuyNameColor` `BuyExtraSeconds` `BuyEmote` `BuyBadge` `SongCheck`

##### Staff Commands Added

None.

### Changes

- `.LeaderboardWeeklyCompetition` bumped to display 5 users instead of 3.

##### Commands Changed

`.LeaderboardWeeklyCompetition`

## 1.4

### New Features

- Weekly Competitions.
    - Alternates between total likes, and total grabs.
    - Start and and on Sunday at midnight (GMT)
    - Can query leaderboard with `.LeaderboardWeeklyCompetition`
    - Can query individual stats with `.MyWeeklyCompetitionScore`
    - Winners get eggplant rewards.
        - 1st gets 25
        - 2nd gets 15
        - 3rd gets 10
    - First place winner also has competition wins statistic increased.
    - Winners will be notified when they place in the top 3 by the bot.
        - If a winner was not online when the competition ended, they will be notified when they next log in.
    - Leaderboard will be displayed 30 minutes into every hour.
- Auto Roulette
    - Automatically runs roulettes every 20 minutes.
        - Roulettes / lotteries only run when there are 10+ people in the waitlist.
        - Lotteries are run on the hour.
    - Toggleable by managers with `SetAutoRoulette`
    - While Auto Roulette is active roulettes will not be able to be manually started.
- Stats rework.
    - Songs Played statistic has been added (Tracked since 1.1)`
        - Query leaderboard with `.LeaderboardSongsPlayed`
        - Query individual stats with `.MySongsPlayed`
    - Competition Wins statistic has been added.
        - Query leaderboard with `.LeaderboardCompetitionWins`
        - Query individual stats with `.MyCompetitionWins` 
    - All personal statistic commands now show ranking, and who is in front of you along with how much.
    - Leaderboard size has been increased from three to five.
- Visual changes
    - Bot username, badges, and icon have now been hidden.
    - Bot visuals are completely different, and appear more visible or less visible based on the importance of a message to you.
    - Bot visuals look equivalent to how they would for a ping for a message meant for everyone to see.
    - Leaderboards, and many other commands now are formatted in a table like fashion. 
- Misc changes
    - `.LastSeen` command has been added. Allows one to see when a user was last active.
    - `.8ball` command has been added.
    - All commands that took a user argument can now also take the ID of the user instead.
    - ANY new person that joins the room will now be pinged. This is a change from just level 1 name changes.
        - Users that have their username start with `NEWUSER` will NOT be pinged.    
    - `!` can now also be used for commands instead of just `.`.
    - A notable bug where users with spaces in their names not being able to be identified by the bot in commands has been fixed. 
    - Three small easter eggs have been added.
    - The bot is now sentient?

##### Global Commands Added

`8ball` `LastSeen` `.LeaderboardCompetitionWins` `.LeaderboardWeeklyCompetition` `.LeaderboardSongsPlayed` 
`.MyCompetitionWins` `.MyWeeklyCompetitionScore` `.MySongsPlayed`   

##### Staff Commands Added

`SetAutoRoulette`

### Changes

- `.WhitelistApprove` and `.WhitelistApprove` can now take URLs instead of just IDs.
- `.Roll` now takes an option argument for the upper limit.
- Many visual formatting changes for a variety of commands.
- `.MyStats` contains the information for the new tracked stats.

##### Commands Changed

`.WhitelistApprove`  `.WhitelistReject`  `.Roll`  `.MyStats`

## 1.3

### New Features

- Whitelist has been added. Songs must be on the whitelist in order to be played on stream.
    - Users can request a song to be added with `.WhitelistRequest`.
        - Can give a URL or ID to identify a song, can also give message.
        - Staff must approve the request to be added to a web page.
        - Wont work if song has previously been rejected or approved.
    - RDJs+ can approve a song for the whitelist with `.WhitelistApprove`
    - RDJs+ can reject a song from the whitelist with `.WhitelistReject`
    - RDJs+ can drop a song from the review process with `.WhitelistDrop`
    - RDJs+ can review a request song with `.WhitelistReview`
    - Can get link to whitelist with `.WhatsWhitelisted`.
    - Can get link to reject list with `.WhatsWhitelistRejected`
    - Can get link to page explaining the whitelist process with `.WhitelistHelp`.
    - _Those who play a song not on the whitelist will be booth banned for 1 hour._
- Bouncers+ can do the `.StartStream` command.
    - Enables skipping songs if not on the whitelist.
        - Waitlist will be locked and cleared for 60 seconds when this happens.
    - Turns waitlist cycle off
    - Sets stream title as `Lex is LIVE at https://www.twitch.tv/mrtlexify` 
    - Sets bot to ignore cooldown times for songs played before the command was called.
    - Changes the rooms welcome message to notify users of the whitelist being active.
    - `StreamerMode` can be used to query whether streamer mode is currently active or not.
- Bouncers+ can do the `.EndStream` command.
    - Disables skipping songs if not on the whitelist
    - Turns waitlist cycle on
    - Sets stream title as `It is unknown when Lex will next go live.`
    - Sets the rooms welcome message back to normal.
- `.SoftSkip` can be used to skip the current DJ and then move them to a specified spot.
    - Defaults to position 5
- `.Unblacklist` can be used to unblacklist a song.
- `.Emotes` can be used to link to default RCS emotes, as well as the room emotes. 

##### Global Commands Added

`WhitelistRequest` `WhatsWhiteListed` `WhatsWhitelistRejected` `WhitelistHelp` `Emotes`

##### Staff Commands Added

`WhitelistReview` `WhitelistReject`  `WhitelistApprove`  `SoftSkip` `StartStream` `EndStream`

### Changes

- `SongInfo` now displays the ID even if it is the first time a song played.
- `Blacklist` now takes an optional reason argument.

##### Commands Changed

`.SongInfo` `.Blacklist`

 
## 1.2

### New Features

- Users will now be banned from the booth if they are afk for more than 3.5 hours.
    - A warning will be given 15 minutes before the user is banned from the booth.
    - Talking, leaving the room, or joining the room automatically unban the user from the booth.
        - This will NOT interfere with regular booth bans.
        - Afk messages will not count towards resetting the afk timer.
    - Managers+ will __NOT__ be kicked for being AFK for extended periods of time.
    - Managers+ can set the max AFK time via `.SetMaxAfkTime`.
    - Managers+ can disable / enable AFK kicking via `.SetAfkKick off|on`
- Songs now have a cooldown of 6 hours.
    - If a user plays a song that is on cooldown, they will be moved to the #5 spot in the waitlist
        - If they play another song on cooldown a second time in a row, they will simply be skipped.
    - Songs auto skipped by the bot will not reset cooldown time.
    - Managers+ can use the `SetNoCooldownBefore` command to "soft reset" cooldowns.
    - Managers+ can set the cooldown time via `.SetSongCooldownTime`
        - This time can be queried by anyone with `.SongCooldownTime`
    - Managers+ can disable / enable song cooldowns via `.SetSongCooldowns on|off`
- The bot will now display a fact about the server every 5 minutes, provided people are currently talking in chat.
    - Managers+ can disable / enable this via `.SetAutoHint on|off`
- The bot will now greet users who name change from NEWUSER with a welcome message and a link to UI help, the rules, and commands.    
- Songs whose title imply 8d audio will automatically be skipped.
- One can now query the current song's information with `.SongInfo`
    - Displays number of times the song has been played
    - Displays who last played the song
    - Displays when it was last played
    - Displays how many times it has been played
    - Displays who first played the song (Tracking starts with this update)
- Duration output is now in the format `<days>d <hours>h <minutes>m <seconds>s` instead of `<days>:<hours>:<minutes>:<seconds>`
- `.SetDjCycle` can now be used to enable or disable Dj Cycle.
- `.Gang` returns :)

##### Global Commands Added

`SongCooldownTime` `AfkKickTime`  `SongInfo`  `Gang`

##### Staff Commands Added

`SetSongCooldowns` `SetSongCooldownTime`  `SetAfkKick`  `SetAfkKickTime`  `SetAutoHint`  `SetNoCooldownBefore`  `SetDjCycle` 

### Changes

- Informative commands (ones that you can @ at others) now all have a cooldown of three seconds.
    - This is intended to reduce spam from multiple people doing the commands at once to help someone.
- `WhatsBlackListed` now points to an update blacklist.
- `.RCS` now has a link directly to the chrome extension.
- `.Youtube` now has a link to tampermonkey tutorial.
- `.Skip` call permission has been changed from RDJ to Bouncer.
- All informative commands (Those you can @ others with) now have a cooldown of 3 seconds.

##### Commands Changed

`.Commands` `.Help` `.Delay`   `.WhatsBlackListed`   `.RCS`   `.YouTube`
 
## 1.1

### New Features

- `.NextStream` response can be dynamically updated via `.SetNextStream`
    - Start time will be automatically extracted from stream title.
    - `.NextStream` will give ETA if start time is found in stream title.
- Blacklist can now be dynamically updated via `.Blacklist`
- Max song length can now be dynamically updated via `.SetMaxSongLength`
    - Can be viewed via `.MaxSongLength`, or `.MSL`
- New `.Rules` command gives link to rules section of documentation.
- New `.FAQ` command gives link to FAQ section of documentation
- New `.Version` command lists the bot version, and displays links to upcoming and previous updates.
- Command usage is now being tracked
    - `.Commands` Now only shows most used commands.
    - `.Commands` Now displays link to the command documentation page. 

##### Global Commands Added

`FAQ` `MaxSongLength` `Rules`   

##### Staff Commands Added

`SetMaxSongLength` `SetNextStream` `Blacklist`  

### Changes

- `.Delay` cooldown has been changed from 60 minutes to 30 minutes.
- Added `.help` and `.h` aliases for `.HelpImNew`
- Added `.cmds` alias for `.Commands`
- Total songs played are now silently being tracked. 
- Many internal changes.

##### Commands Changed

`.Commands` `.Help` `.Delay`
