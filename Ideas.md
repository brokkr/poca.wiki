## Features
* Renaming files from metadata
* max_mb supplemented by max_episodes

## Code
* List comprehension might simplify and shorten the code a bit? Especially the 'channel' functions...
* More class based
* sqlite logging?
* ~~ditch feedparser dependency?~~ Feedparser seems to be [alive and well](https://github.com/kurtmckee/feedparser/graphs/contributors) and ported/porting to Python 3. Fixing the external dependencies to Mutagen and Feedparser seems to be the way to go here.
* Fewer assumptions, more testing, e.g. [about feeds](about feeds). 
* Port to Python 3

## Issues

### Configuration
* Check conf version number 
* Fewer required options, more defaults
* Default download directory (use os to get user home and replace default)
