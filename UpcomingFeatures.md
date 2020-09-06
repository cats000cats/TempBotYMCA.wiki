# Upcoming Bot Features

Have ideas not listed here? Let a staff member know, and they may be added.

## Planned For  v1.2

- ##### Waitlist AFK Kick 
    
    - Will be kicked if in waitlist for more than 4 hours without speaking.
    - Prompt will be given after 4 to talk within the next 15 minutes.
        - User will be __permanently banned__ from the booth if they dont talk in this time.
            - Afk messages will not work.
        - User will be unbanned from the waitlist the next time they talk.
            - This is separate from a classic booth ban. 
    - The AFK and prompt time will both be dynamically settable. 
            
- ##### Song Cooldowns
    
    - Songs will have a 5 or 6 hour cooldown before they can be played again.
        - This isn't as bad as it seems, as there are many versions of a single song.
    - The cooldown will be able to be soft reset for streams.
    - These will be configurable.
    - Warn if a title is similar to a song on the history.

- ##### Auto Help

    - Will occasionally display helpful information.
        - Link to RCS
        - Link to Rules / FAQs
        - Link to Commands
        - Link to UI Help
        - etc.
    - New users will automatically have the `HelpImNew` text @ them.
    - Can be enabled / disabled.
    
- ##### 8D Audio Ban
    - Auto skip songs where the title implies 8D audio.

## Planned

- ##### Stream Long Competitions
    - Will have prize pool of around 50 points.
        - May be based on highest liked song, or highest grabbed song on stream.
         - Possibility of having multiple winners?
    - Competition wins will be tracked on ones stats, and have a leaderboard.
    
- ##### Ability to Spend Points
    - Possible Rewards
        - Skip to #10 in waitlist
        - Delay cooldown reset
        - Custom colored non animated name.
        - Custom or semi-custom badge (not to be confused with icon)
        - Slight change in chat color?
        - Custom emote(s)?
    - Would provide good synergy with the competitions feature.
    - Ability to gift points to others.
    
- ##### Auto Rejoin on Disconnect
    - Would automatically place the user back in the waitlist in the case they disconnect.
    - Will track time since disconnect and move them to where they would have been had they not disconnected.
        - Will not work if their song would have been played during the time they were gone.
            - If this wasn't the case people could use to artificially delay themselves.
    - Behavior may be different on stream vs off stream.
    
- ##### Auto Detect Stream Changes
    - Detect when stream starts and end.
        - Change nextstream title.
        - Notify when title changes
        - Auto disable / enable DJ cycle.
        - Features that behave differently on vs off stream will be updated.
        
- ##### Skip Unavailable Songs
    - Skip songs that have been removed from youtube / soundcloud.
    - Skip songs not available to most people. 
    - This would be added with the __Song Check__ feature
        
- ##### Song Check
    - Check if song is blacklisted or has been played recently.
    - Check if song is available in all places.
    - Should prevent people from getting unnecessarily skipped.
    - This would be added with the __Skip Unavailable Songs__ feature.
    
- ##### Stats Update
    - Staff will be able to query anyones stats.
    - Individual stat commands will show ones ranking on leaderboards.
  
- ##### Auto Roulette
    - Automatically runs roulettes every 20 minutes.
    - Automatically runs lotteries on the hour.
    - Will be toggleable
        - Roulettes / lotteries will not be able to be manually started while active. 
    
## Plausible

- ##### Increased Waitlist Size
    - Bot will lock the waitlist and emulate its size being more than 50.
        - One would have to do a command to be added to the waitlist.
    - Would likely only apply during streams, or auto enable once waitlist was near max capacity.
    

        