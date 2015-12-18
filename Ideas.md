## Current priority
* Implement [New Architecture](https://github.com/brokkr/poca/wiki/New-Architecture)
* Check up on the whole UTF/Mutagen affair and figure out what is working and what is missing

## Features
* Add/remove subscription from command line
* Fewer required options, more defaults
    * Name could be acquired from the Tree?
    * max_mb could be disabled (or default to something ridiculously high) if not present (just keep 'em coming?)
    * Base directory could default to ~/poca or ~/Music/poca
* Only override defaults with legitimate settings and settings combinations (utf8/2.4)
* Renaming files from metadata
* max_mb supplemented by max_episodes

## Code
* List comprehension might simplify and shorten the code a bit? Especially the 'channel' functions...
* More class based
* sqlite logging?
* ~~ditch feedparser dependency?~~ Feedparser seems to be [alive and well](https://github.com/kurtmckee/feedparser/graphs/contributors) and ported/porting to Python 3. Fixing the external dependencies to Mutagen and Feedparser seems to be the way to go here.
* Fewer assumptions, more testing, e.g. [about feeds](about feeds). 
* Port to Python 3