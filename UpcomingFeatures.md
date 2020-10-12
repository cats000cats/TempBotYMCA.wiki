# Upcoming Bot Features

Have ideas not listed here? Let a staff member know, and they may be added.

## Planned For  v1.3

- ##### Stream Long Competitions
    - Will have prize pool of around 50 points.
        - May be based on most liked song, most grabbed song, total grabs, or total likes on stream.
        - May have multiple winners divide the prize pool
    - Competition wins will be tracked on ones stats, and have a leaderboard.
    - Must go for a minimum time for prizes to be awarded.
    
- ##### Stats Update
    - Staff will be able to query anyones stats.
    - Individual stat commands will show ones ranking on leaderboards.
    - Number of songs played will now have a leaderboard (Has been silently tracked since v1.1)
    - Leaderboard size will be increased from 3 to 5.
    
- ##### Auto Roulette
    - Automatically runs roulettes every 20 minutes.
    - Automatically runs lotteries on the hour.
    - Will automatically start running when the waitlist has 20 or more people
        - Will automatically disable when the waitlist has less than 15 people
    - Will be toggleable
        - Roulettes / lotteries will not be able to be manually started while active.
    
    
- ##### Stream Convenience
    - Single command to start stream activities.
        - Will disable dj cycle
        - Will start stream competition
        - Will update `.NextStream` text.
        - Will soft reset song cooldowns
    - Single command to end stream activities.
        - Will enable dj cycle
        - Will end stream competition
        - Will update `.NextStream` text.

## Planned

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
   
    
## Plausible

- ##### Increased Waitlist Size
    - Bot will lock the waitlist and emulate its size being more than 50.
        - One would have to do a command to be added to the waitlist.
    - Would likely only apply during streams, or auto enable once waitlist was near max capacity.
    

        