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

## Quick Navigation

[Blacklist](#blacklist)  
[CancelLuckGame](#cancelluckgame)  
[Lottery](#lottery)  
[Roulette](#roulette)  
[SetMaxSongLength](#setmaxsonglength)  
[SetNextStream](#setnextstream)  
[Skip](#skip)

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

### Skip

Aliases: [_Skip_]

Rank: _Resident DJ_

Usage: `.Skip`

Skips the current song.

This command has a 10 second cooldown to help prevent double skips.

##### Examples

`.Skip` - Skips the current song.

  