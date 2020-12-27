# Stxphbot Commands

The following commands can only be used by staff members in The YMCA PlugDJ room.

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

[Blacklist](#blacklist)  
[CancelLuckGame](#cancelluckgame)  
[EndStream](#endstream)   
[Lottery](#lottery)  
[Roulette](#roulette)  
[SetAfkKick](#setafkkick)   
[SetAfkKickTime](#setafkkicktime)   
[SetAutoHint](#setautohint)  
[SetAutoRoulette](#setautoroulette)  
[SetMaxSongLength](#setmaxsonglength)  
[SetNextStream](#setnextstream)  
[SetNoSongCooldownBefore](#setnosongcooldownbefore)  
[SetSongCooldowns](#setsongcooldowns)  
[SetSongCooldownTime](#setsongcooldowntime)  
[Skip](#skip)   
[SoftSkip](#softskip)  
[WhitelistApprove](#whitelistapprove)      
[WhitelistDrop](#whitelistdrop)      
[WhitelistReject](#whitelistreview)   
[WhitelistReview](#whitelistreview)   
[Unblacklist](#unblacklist)   

## Commands

### Blacklist

Aliases: [_Blacklist_]

Rank: _Bouncer_

Usage: `.Blacklist`

Blacklists and then skips the current song.
The songs ID is displayed in the case one wants to un-blacklist the song.

This command has a 5 second cooldown to help prevent double blacklists.

##### Examples

`.Blacklist` - Blacklist and skips the current song.


### CancelLuckGame 

Aliases: [_CancelLuckGame, CancelLottery, CancelRoulette_]

Rank: _Resident DJ_

Usage: `.CancelLuckGame`

Cancels the active roulette or lottery.
A message will be displayed if no roulette or lottery is active.

##### Examples

`.CancelLuckGame` - Cancels a lottery or roulette.


### EndStream

_Aliases: [EndStream]_

_Rank: Bouncer_

Usage: `.EndStream`

Turns off stream mode for the bot.
DJ cycle is enabled. 
The next stream text is changed to 'It is unknown when Lex will next go live...'. 
The whitelist is deactivated, and all songs not on the blacklist will be able to be played.

##### Examples

`.EndStream` - Disables streamer mode.


### Lottery

Aliases: [_Lottery_]

Rank: _Resident DJ_

Usage: `.Lottery [<minutes=5>]`

Starts a new lottery with a length of `<minutes>`. 
When the lottery ends, a winner will be picked from all users who are currently in the waitlist and had talked while the lottery was active.
The winner will be moved to the #2 spot in the waitlist.
If no one qualified to win the lottery, a message indicating as such will be displayed.
In the case one does not specify an argument for `<minutes>`, or provides an invalid one, a default of 5 minutes is used.

This command will fail and issue a warning if another roulette or lottery is already running. 
Use `.cancelLuckGame` to cancel an existing roulette or lottery.

##### Examples

`.Lottery` - Starts a lottery with a length of 5 minutes.  
`.Lottery 2` - Starts a lottery with a length of 2 minutes.  
`.Lottery -1` - Starts a lottery with a length of 5 minutes, since the input is invalid.


### Roulette

Aliases: [_Roulette_]

Rank: _Resident DJ_

Usage: `.Roulette [<minutes=5>]`

Starts a new roulette with a length of `<minutes>`. 
When the roulette ends, a winner will be picked from all users who are currently in the waitlist and had talked while the roulette was active.
The winner will be moved to a random spot in the waitlist, ranging from one more than their current position through the #2 spot.
If no one qualified to win the roulette, a message indicating as such will be displayed.
In the case one does not specify an argument for `<minutes>`, or provides an invalid one, a default of 5 minutes is used.

The command will fail if another roulette or lottery is already running. 
Use `.cancelLuckGame` to cancel an existing roulette or lottery.

##### Examples

`.Roulette` - Starts a roulette with a length of 5 minutes.  
`.Roulette 2` - Starts a roulette with a length of 2 minutes.  
`.Roulette -1` - Starts a roulette with a length of 5 minutes, since the input is invalid.


### SetAfkKick

Aliases: [_SetAfkKick_]

Rank: _Manager_

Usage: `.SetAfkKick on|off`

Enables or disables banning users from the booth if they've been AFK in the waitlist for too long.

##### Examples

`.SetAfkKick on` - Enables afk kicking. Users will no longer be kicked.   
`.SetAfkKick off` - Disables afk kicking. Songs can be played frequently and the bot will not auto skip them.


### SetAfkKickTime

Aliases: [_SetAfkKickTime_]

Rank: _Manager_

Usage: `.SetAfkKickTime <seconds>|<timeUnits...>`

Sets the maximum amount of time one can be AFK for before they get banned from the booth.
The time must be between one hour and one week.

##### Examples

`.SetAfkKickTime 3600` - Sets the afk kick time, using the `<seconds>` version of the parameter.   
`.SetAfkKickTime 3d 4h 5s` - Sets the afk kick time as three days, four hours, and five seconds. 
This uses the `<timeUnits>` version of the parameter.


### SetAutoHint

Aliases: [_SetAutoHint_]

Rank: _Manager_

Usage: `.SetAutoHint on|off`

Enables or disables the bot from giving hints related to the server every five minutes.

##### Examples

`.SetAutoHint on` - Allows the bot to give hints.   
`.SetAutoHint off` - Disables the bot from giving hints. 


### SetAutoRoulette

_Aliases: [SetAutoRoulette]_

Usage: `.SetAutoRoulette on|off`

Enables or disabled auto roulette. A message will be displayed if the AutoRoulette state would not change.

##### Examples

`.SetAutoRoulette on` - Enables auto roulette.

`.SetAutoRoulette off` - Disables auto roulette.


### SetDjCycle

Aliases: [_SetDjCycle, DjCycle, SetCycle, Cycle_]

Rank: _Manager_

Usage: `.SetDjCycle on|off`

Enables or disabled DJ Cycle. If one tries to set the cycle to its current state, a response will indicate as such.

##### Examples

`.SetDjCycle ON` - Enables DJ cycle.   
`.SetDjCycle off` - Disables DJ cycle.

### SetMaxSongLength

__Aliases__: [_SetMaxSongLength_]

__Rank__: _Manager_

__Usage__: `.SetMaxSongLength <seconds>`

Sets the max song length for the current room.
The given value must be between one minute and one day.
If the value given does not fall within this range an error message will be displayed.

##### Examples

`.SetMaxSongLength 420` - Sets the max song length to 7:00.


### SetNextStream

Aliases: [_SetNextStream_]

Rank: _Manager_

Usage: `.SetNextStream <DisplayText>`

Sets the text to be displayed when users call the `NextStream` command. 
The display text entered will be repeated back to the caller of this command.
If the display text has a starting time for the stream, the time will be extracted.
The extracted time will be used to give an ETA when users call `NextStream`. 
If a starting time couldn't be extracted from the text, a warning will be displayed.
A warning will also be displayed if a starting time was found, but it was in the past.
In the case a starting time found, and it occurs in the future, the time will be displayed in UTC, 
and the ETA will be displayed.

One can define a starting time by specifying the month, day, time, period, and timezone of the streams start time.
If the month is undefined the current month will be assumed.
If the timezone is undefined, PST will be used.
If the period is undefined, AM will be used.
One can use "Today" and the current date will be used as the day of the next stream. 
In the case where both "Today" and a date are in `<DisplayText>`, the date will hold priority. 

##### Examples

`.SetNextStream Next Stream is on Sept 1st 2020 1:00 PM` - Sets the next stream display text. A time of Sep 1st 1:00 PM PST is extracted.   
`.SetNextStream Round 100 Today 2 PM` - Sets the next stream display text. A time of the current date, 2:00 PM is extracted.   
`.SetNextStream Stream later today` - Sets the next stream display text. No time is extracted.   


### SetNoSongCooldownBefore

Aliases: [_SetNoSongCooldownBefore_]

Rank: _Bouncer_

Usage: `.SetNoSongCooldownBefore <seconds>|<Date>|Now`

Sets a moment in time where, if songs were last played before that moment, they can be played again, 
even if their cooldown wouldn't normally allow.
This should be used for when streams start, so even if a song was played just before stream it can be played again.
The `<Date>` argument assumes the current year.
The `<seconds>` argument takes the number of seconds after the Unix epoch. It must be a number greater than zero.
One cannot use a date in the future.

##### Examples

`.SetNoSongCooldownBefore 10` - Soft resets cooldowns played 10 seconds after the Unix epoch.
`.SetNoSongCooldownBefore Sept 21st 8:00 PM PST` - Soft resets cooldowns played before Sept 21, 8:00 PM PST.
`.SetNoSongCooldownBefore NOW` - Soft resets cooldowns played before the command was called.


### SetSongCooldowns

Aliases: [_SetSongCooldowns_]

Rank: _Manager_

Usage: `.SetSongCooldowns on|off`

Enables or disables song cooldowns.

##### Examples

`.SetSongCooldowns on` - Enables song cooldowns. Songs will be skipped if they are played too frequently.
`.SetSongCooldowns off` - Disables song cooldowns. Songs can be played frequently and the bot will not auto skip them.


### SetSongCooldownTime

Aliases: [_SetSongCooldownTime_]

Rank: _Manager_

Usage: `.SetSongCooldownTime <seconds>|<timeUnits...>`

Sets the amount of time that must pass before a song can be played again.
The time must be between one hour and one week.

##### Examples

`.SetSongCooldownTime 3600` - Sets the song cooldown time as an hour, using the `<seconds>` version of the parameter.
`.SetSongCooldownTime 3d 4h 5s` - Sets the song cooldown time as three days, four hours, and five seconds. 
This uses the `<timeUnits>` version of the parameter.


### Skip

Aliases: [_Skip_]

Rank: _Bouncer_

Usage: `.Skip`

Skips the current song.

This command has a 10 second cooldown to help prevent double skips.

##### Examples

`.Skip` - Skips the current song.


### SoftSkip

_Aliases: [SoftSkip]_

_Rank: Bouncer_

Usage: `.SoftSkip [<Position=5>]`

Skips the current DJ, and then moves the user to the provided position.
If the waitlist is shorter than the wanted position, the user won't be moved.

##### Examples

`.SoftSkip` - Skips the DJ, and then moves them to position 5.   
`.SoftSkip 10` - Skips the DJ, and then moves them to position 10.


### StartStream

_Aliases: [StartStream]_

_Rank: Bouncer_

Usage: `.StartStream`

Turns on stream mode for the bot.
When this command is run, the waitlist is cleared and locked for one minute, and then unlocked.
DJ cycle is disabled. 
The next stream text is changed to 'Lex is live at https://www.twitch.tv/mrtlexify'. 
Song cooldowns are set to only apply after the time this command was called.
The whitelist is activated, and songs not on the whitelist will cause the player to be banned for an hour from the booth.

##### Examples

`.StartStream` - Enables streamer mode.


### WhitelistApprove

_Aliases: [WhitelistApprove, Approve, WhitelistAdd, Add]_

_Rank: RDJ_

Usage: `.WhitelistApprove <SongID> [<Message=No message>]`

Adds a song to the whitelist with a given ID. If a song with the SongID doesn't exist, a message will state as such.
The `Message` argument provides additional context on why the song was approved. It is displayed on the whitelist page.
The approved song is removed from the request queue.
The users who requested the song and are online will be pinged with the decision to approve their song.

##### Examples

`.WhitelistApprove 123456789` - Approves the song with the ID _123456789_.   
`.WhitelistApprove 123456789 Author tweeted its fine to play on twitch here: <URL>.` - Approves the song with the ID _123456789_, and gives the reason.


### WhitelistDrop

_Aliases: [WhitelistDrop, Drop]_

_Rank: RDJ_

Usage: `.WhitelistDrop <SongID>`

Drops a song from the review process. 
This should be used when one does not want to reject the song because they are not sure if it is non DMCA or not, but does
not want it taking up review queue space.
Unlike `WhitelistReject`, users can still submit requests for the same song in the future.
The users who requested the song and are online will be pinged with the decision to drop their request.

##### Examples

`.WhitelistDrop 123456789` - Removes the song with the ID _123456789_ from the review process.   


### WhitelistReject

_Aliases: [WhitelistReject, Reject]_

_Rank: RDJ_

Usage: `.WhitelistReject <SongID> [<Reason=Unknown Reason>]`

Adds a song to the reject list with a given ID. If a song with the SongID doesn't exist, a message will state as such.
The `Reason` argument should describe why the song was rejected, and is displayed on the reject list page.
The rejected song is removed from the request queue.
The users who requested the song and are online will be pinged with the decision to reject their song.


##### Examples

`.WhitelistReject 123456789` - Rejects the song with the ID _123456789_.
`.WhitelistReject 123456789 Author said no playing this on stream.` - Rejects the song with the ID _123456789_, and gives the reason.


### WhitelistReview

_Aliases: [WhitelistReview, Review]_

_Rank: RDJ_

Usage: `.WhitelistReview`

Pops a request from the request queue, and shifts it to the back of the queue. The SongID, URL, and Additional Information
the requester provided are displayed. If there are no songs to review, it is stated as such.

##### Examples

`.WhitelistReview` - Reviews the next user song request.

 
### Unblacklist

_Aliases: [Unblacklist]_

_Rank: Bouncer_

Usage: `.Unblacklist <SongID>`

Removes a song from the blacklist. A message will be displayed if the wanted song is not blacklisted. 

##### Examples

`.Unblacklist 123456789` - Removes a song from the blacklist that has the ID of 123456789.