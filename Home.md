# The YMCA

Welcome to the documentation home for The YMCA, the PlugDJ community run by MrTLexify.

## Rules 

### Songs

* Songs over 7:00 will be automatically skipped.
* Songs on the blacklist will be automatically skipped.
* Songs that have more dislikes than likes after 30 seconds will be automatically skipped.
* Recently played songs (those on the DJ History) will be skipped.
* Perk jingles and their remixes are banned. One can be temporarily banned from the booth or from the YMCA for playing them.
* 8d audio is not allowed and will be skipped.
* Do not play obnoxiously loud songs. Check with staff if you are unsure about the song in question.

### Chat

* Do not spam.
* Do not post inappropriate pictures.
* Do not ask for skips if you dislike the song. Downvote and it will be skipped if others dont like it either.
* No racism / sexism / etc. Use some common sense please.
* Keep politics / religion talk to a minimum.
* Do not ping MrTLexify, it will result in a mute!
* Do not encourage others to break the rules. It can result in a punishment equivalent to the rule you encouraged others to break.

Tag a moderator in the PlugDJ for clarification questions about any of these rules.

## Stream Mode

When MrTLexify is live, the room will go into streamer mode.
During this time only songs on the whitelist are allowed to play. 
The whitelist is a list of non DMCA music that can be found [here](Whitelist).
__If an individuals attempts to play a song that is not on the whitelist during stream, they will be booth banned for 1 hour.__
Note that one __MUST__ use the exact song on the whitelist. 
Even if a youtube song has been whitelisted, that does __NOT__ mean the same song on soundcloud has been whitelisted.

### Adding Songs to the Whitelist

There is a process any one can use to add new songs to the whitelist.

1. Find the ID of a song you wish to have added to the whitelist (`.SongInfo` will display the ID of the current song),
or get the Youtube or Soundcloud URL. Make sure to the best of your knowledge that the requested song is allowed to play on streams.

2. Type `.Request <SondID>|<URL> [<Additional Info>]` into the chat, where _SongID_ would be the ID from `.SongInfo`, 
_URL_ would be the URL to a Youtube or Soundcloud song, and _Additional Info_ is an optional part that allows you to give
more context about why you believe the song should be whitelisted. Note that command only needs the _SongID_ OR the _URL_, not both.
 You can find examples for this command [here](Commands#whitelistrequest).
In the case the song is already whitelisted or has been previously rejected, you will be notified right away.
<br><br>
__It is highly recommended you specify something in the additional info section.__ This will allow a moderator to more quickly determine if the song
should be added to the whitelist or not. If a moderator believes it may take a while to determine if your song will be added to the whitelist, they may
decide to look at other requests before yours!

3. Wait until a moderator approves or denies your song request. As long as you are online, the bot will ping you when a
mod makes their decision. In the case the moderators are behind on reviewing songs, one can use the [Delay](Commands#delay)
command to move themselves back a few spots in the wait list to give themselves more time. Note that this can only be done
every 30 minutes. If one can't delay because the command is on cooldown, it is recommended to have a backup song that is 
already on the whitelist. __Remember that if you reach the DJ spot without your song being whitelisted, you will be banned from
the waitlist for one hour__.

## FAQ

### What is RCS?

RCS is an add on to the site that greatly increases its functionality. 
It allows one to automatically join the waitlist, automatically upvote / downvote, chat in color, view emotes and more.
It also allows allows you to see the customization for _The YMCA_, which adds many more emotes (including Lex's), improves bot formatting, etc.

Use [this link](https://chrome.google.com/webstore/detail/radiant-community-extensi/gfffnbhinkdleedlodeeodpaipoeonoa) if you are on chrome, otherwise 
[download it here](https://rcs.radiant.dj/)

### Why did my song get skipped?

A song will get skipped if its more than the rooms max time limit (usually 7:00), on the blacklist, or was recently played. [See the rules for more detail.](#rules)

### Why cant I add songs from youtube?

[See this youtube video.](https://rb.gy/dievoh)

### How can I use commands?

[See the bots commands here](Commands)

### How can I move up the waitlist faster?

If MrTLexify is streaming, watch for _roulettes_ or _lotteries_. These occur about every 20 minutes, and one just needs to talk in chat to enter one.
If won, a roulette will move you up a random number of spots, and a lottery will move you to the #2 spot in the waitlist.

## The YMCA Bot

The YMCA's bot is __stxphbot__. Unlike most rooms, the bots commands are prefixed by the `.` character.

See the [commands page](Commands) for a list of commands all users can call.  
See the [staff commands page](StaffCommands) page for a list of commands staff can use.  
See the [upcoming features](UpcomingFeatures) page for a list of upcoming features for the bot.  
See the [change log](ChangeLog) page for the bot's previous versions and changes.  