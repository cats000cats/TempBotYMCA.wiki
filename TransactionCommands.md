# Transactional Commands

The following commands can be used by any user on PlugDJ.
__However, unlike regular commands, these commands require points (eggplants) to call__.
The result of the command is not always immediate, as one can see with some of the commands
used to purchase cosmetics.

__It is highly recommended one downloads [RCS](https://rcs.radiant.dj/). It not only greatly expands the functionality of the site, but will also allow the bot to format command output in a more visually appealing way.__

### Calling Commands

One can call a command by prefixing the command name with a `.` or `!` character.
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

[BuyBadge](#buybadge)   
[BuyEmote](#buyemote)   
[BuyExtraSeconds](#buyextraseconds)   
[BuyNameColor](#buynamecolor)   
[BuyPosition](#buyposition)   
[BuyPrimaryColor](#buyprimarycolor)   
[BuySecondaryColor](#buysecondarycolor)   
[Gift](#gift)   

## Commands

### BuyBadge

_Aliases: [BuyBadge, BB]_

_Cost: 100_

Usage: `.BuyBadge <Description>`

Purchase a custom badge for oneself. The badge can be whatever one wants, provided it is not against TOS.
`<Description>` should simply be a message that links to the image / gif one wants to have as their badge.
Note that badges have a size of 24x24 pixels, so make sure the wanted image looks fine when scaled down to that size.
See the examples below for some examples. Since badges need to be manually added and reviewed, PlugDJ will not be 
immediately updated with your wanted emote. Once the badge has been added, you will receive a message
next time you talk or log into the room stating that your badge has been added. In the case your badge was rejected for
whatever reason, you will receive a message that states the reason why and whether your points have been refunded.

##### Examples

`.BuyBadge I want this: https://cdn.betterttv.net/emote/5fc719459d3548463344ce55/2x` - Requests for a personalized badge.


### BuyEmote

_Aliases: [BuyEmote, BE]_

_Cost: 50_

Usage: `.BuyEmote <Description>`

Purchase an emote to be added to the room. Unlike a regular request for an emote, this emote can be whatever one wants,
and has whatever name one wants, provided it is not against TOS. `<Description>` should simply be a message that states
the wanted name for the emote, and provides a link to the image / gif one wants to use for an image. Note that with 
default browser settings, emotes can be a max size of 36x60 pixels, so make sure the wanted image looks fine when scaled
down to that size. See the examples below for an example of using this command. Since emotes need to be manually 
added and reviewed, PlugDJ will not be immediately update with your wanted emote. Once the emote has been added, you will
receive a message next time you talk or log into the room stating that your emote has been added. In the case your emote
was rejected for whatever reason, you will receive a message that states the reason why and whether your points have been
 refunded.

##### Examples

`.BuyEmote I want an emote with the name "MyJam" that looks like this: https://cdn.betterttv.net/emote/5fc719459d3548463344ce55/2x` - Requests for a personalized emote.


### BuyExtraSeconds

_Aliases: [BuyExtraSeconds, BES]_

_Cost: Varies_

Usage: `.BuyExtraSeconds <Seconds>`

Buys `<Seconds>` amount of seconds that one can use to play over the current song length. Every 15 seconds bought costs
1 point. If the seconds bought is not a multiple of 15, the cost will be rounded up. So for example, if one were to buy
20 seconds, it would cost 2 points, even though one could buy 30 seconds for 2 points. Therefore, one should always buy
in increments of 15 seconds. One can see how many extra seconds one has via `.MyExtraSeconds`. When one plays over the 
maximum song length, the extra seconds will be subtracted from ones extra seconds. A maximum of 5 extra minutes can be
played over the song length via this method. A maximum of 1500 seconds can be bought at one time.

##### Examples

`.BuyExtraSeconds 120` - Buys 2 minutes worth of extra seconds for a cost of 8 points.


### BuyNameColor

_Aliases: [BuyNameColor, BNC]_

_Cost: 250 or 50_

Usage: `.BuyNameColor <ArgumentName>`

Requests a color for ones name in chat. If one already has bought a custom name color, it only costs
50 points to change ones color. The color should not be too dark, so the name does not blend in with a black background.
See the examples below on how this command should be used. Since colors need to be manually added, PlugDJ will not be 
immediately updated with your wanted color. Once the color has been changed, you will receive a message next time you talk
or log into the room stating that your name color has been changed.

##### Examples

`.BuyNameColor Orange` - Requests ones name color be changed to orange.

`.BuyNameColor #FFFFFF` - Requests ones name color be changed to white.


### BuyPosition

_Aliases: [BuyPosition, BP]_

_Cost: Varies_

Usage: `.BuyPosition <WaitlistPosition>`

Buys a position in the waitlist. This command costs the difference between the wanted position and the current position
of the caller. For example, if the user was at position 10 of the waitlist, and wanted to buy position 3, it would cost
7 points. This command has a 1 hour cooldown after being used. If it is called again before an hour has passed, the 
minutes remaining before it can be called again will be displayed. One must be in the waitlist for this command to work,
and the wanted position must be lower than the current position the caller has.

##### Examples

`.BuyPosition 1` - Moves the caller to the number 1 spot.


### BuyPrimaryColor

_Aliases: [BuyPrimaryColor, BPC]_

_Cost: 250 or 50_

Usage: `.BuyPrimaryColor <Color>`

Requests for a color tint to ones regular messages in chat. If one already has bought a primary chat color, it only costs
50 points to change ones color. The color should have all its RBG channels be greater than 100 on 255 value scale, so the
text does not blend in with a black background. If one wants to keep their primary color as white, and instead wants color
for special occasions, it is highly recommended to look at `BuySecondaryColor` instead. See the examples below on how this
command should be used. Since colors need to be manually  added, PlugDJ will not be immediately update with your wanted 
color. Once the color has been changed, you will receive a message next time you talk or log into the room stating that
your primary color has been changed.

##### Examples

`.BuyPrimaryColor 100 255 100` - Requests for a light green color. Notice how all channels remain above or equal to 100.

`.BuyPrimaryColor Orange` - Requests for a orange color. An orange color with all channels above 100 will be provided.


### BuySecondaryColor

_Aliases: [BuySecondaryColor, BSC]_

_Cost: 250 or 50_

Usage: `.BuySecondaryColor <Color>`

Requests for a color tint to emote messages in chat. You can do an emote message by typing `/me <Message>` in chat.
If one already has bought a secondary chat color, it only costs 50 points to change ones color. The color should have 
all its RBG channels be greater than 100 on 255 value scale, so the text does not blend in with a black background. 
See the examples below on how this command should be used. Since colors need to be manually added, PlugDJ will not be 
immediately updated with your wanted color. Once the color has been changed, you will receive a message next time you 
talk or log into the room stating that your secondary color has been changed.

##### Examples

`.BuySecondaryColor 100 255 100` - Requests for a light green color. Notice how all channels remain above or equal to 100.

`.BuySecondaryColor Orange` - Requests for a orange color. An orange color with all channels above 100 will be provided.


### Gift

_Aliases: [Gift]_

_Cost: Varies_

Usage: `.Gift [@]<username>|<UserID> <Amount>`

Gifts a specified user `<Amount>` points, were `<Amount>` is a positive integer.
The user must have joined the room previously for the points to be given to them.
The user specified doesn't have to be online to be gifted.
One must actually have `<Amount>` points to spare. 

##### Examples

`.Gift stxphbot 5` - Gifts stxphbot 5 points.

`.Gift 12345 25` - Gifts the user with an id of `12345` 25 points.