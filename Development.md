## Before 0.3
* ~~Ensure that all output goes through output.Out class (no print)~~
* ~~Default configuration file is written from python string rather than copied from (presumed) location in file system.~~
* ~~Outcome is used on all file operations occuring outside of config and channel~~
* ~~Exit is used in conjunction with Outcome. If Outcome.success is False, we quit. Exit is only used from 'main program', not from 'services' functions, like those in files.~~
* ~~Output is used consistently to report Outcome.msg. Outcome.msg is concise and includes relevant info, like the name of the directory or file, and when appropriate, includes the Error.message.~~
* ~~Minimize 'custom' output. Stick to the concise msg's of Outcome.~~
* ~~Reimplement file logger~~
* Testing...

## Timeline
* 0.3: Push to master branch of new architecture. Basic functionality supported (i.e. no metadata manipulation, basic silent and non-silent downloads, file logging)
* 0.3.1: Revised output handling, debug output option, awareness of info-error-critical levels
* 0.4: ID3 tagging reimplemented using mutagen. 

## Possible features
* Maximum can be specified as space and/or number of episodes or left out entirely.
* Support for .ogg and other formats
Subscription editing via the command line. Default suggestions (i.e. title) are presented to user. 
* Podcast search engine inclusion: Add new subscription from the command line by searching for the title. 
* Renaming files from tags and/or podcast metadata.
* Web service with frontend: Use Firefox's share functionality to share a feed page with poca and it will add the feed to you subscriptions
* Working your way through: When a narrative podcast - e.g. Welcome to Night Vale, has a large back archive, you'll want to start at the beginning and work your way through. We need a setting that will give you the first ten episodes and then when you send the signal, it will replace those with the next ten and so forth.

## Issues

### Configuration
* Older versions of configuration mya not work with newer versions of the program -> 
  * Check conf version number 
* Missing or invalid text in settings can cause crashes ->
  * Check content as well as tag in config
  * Guess at content as long as url is present?
* User may not realise that default download is on /tmp ->
  * use os to get user home and replace default

### Logging
* Create a separate logger for file logging. A separate handler/formatter is not enough if we want to create a distinct output (no color? less filler?)
* This may require moving all output filler to output module and creating functions for each output type that is merely fed variables (title, size, etc.)
* Download output is not handled by logging instance -> no output in file log
* File logging should be [rotated](http://stackoverflow.com/questions/24505145/how-to-limit-log-file-size-in-python)

### Code
* Extensive logger.debug use along with command line option to get debug info
* ~~Fewer assumptions, more try except.~~
* Port to Python 3

### site specifics
* BBC Newshour entry lengths are wrongly listed, making them 'stop' at 69% download
* The Bugle's old [The Times feed](http://podcast.timesonline.co.uk/rss/thebuglemp3.rss) - and maybe iTunes-oriented feeds in general - do not have entry.ids (amongst other things?) Should we target this (these?) and devise alternate ways?
* Soundcloud feeds do not supply file extensions in entry files names so currently files do not get a file extension. Which means that most audio players do not see them. Example: [No such thing as a fish](http://feeds.soundcloud.com/users/soundcloud:users:11400353/sounds.rss?#)
* [The hidden almanac](http://www.hiddenalmanac.com/feed/podcast/) causes the 'something went wrong' message to show. Investigate.

### Specifics
* ~~Test that all required options for each subscription is set - simiar to settings check~~
* Check to see if feed has  changed since last time before processing
* Due to using sets, to-be-removed entries are listed in random order. It doesn't matter in which order they are deleted but it looks kinda sloppy listing them randomly.
* Documentation: Update man file
* get_size doesn't check for poca_size. This is not normally a problem because the length is in the enclosure but itunes *ptew* does not include bytesize so we always have to check using urlopen.info() That slows things down a bit.