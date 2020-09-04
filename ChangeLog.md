# Bot Version History

Note that the history only includes major and minor versions.
Patch versions will not be displayed.
 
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
