## Before 0.3
* ~~Ensure that all output goes through output.Out class (no print)~~
* ~~Default configuration file is written from python string rather than copied from (presumed) location in file system.~~
* ~~Outcome is used on all file operations occuring outside of config and channel~~
* ~~Exit is used in conjunction with Outcome. If Outcome.success is False, we quit. Exit is only used from 'main program', not from 'services' functions, like those in files.~~
* ~~Output is used consistently to report Outcome.msg. Outcome.msg is concise and includes relevant info, like the name of the directory or file, and when appropriate, includes the Error.message.~~
* ~~Minimize 'custom' output. Stick to the concise msg's of Outcome.~~
* Reimplement file logger
* Testing...

## Timeline
* 0.3: Push to master branch of new architecture. Basic functionality supported (i.e. no metadata manipulation, basic silent and non-silent downloads, file logging)
* 0.3.1: Revised output handling
* 0.3.2: Debug output option, awareness of info-error-critical levels
* 0.4: ID3 tagging reimplemented using mutagen. Includes id3 version and encoding preferences and extensive frame override support. 
* 0.5: Renaming files from tags and/or podcast metadata.
* 0.6: Self-righting: Insuring that the db and the files on disk never get out of sync whatever happens.
* 0.7: Maximum can be specified as space and/or number of episodes or left out entirely.
* 0.8: Support for .ogg and other formats
* 0.9: Subscription editing via the command line. Default suggestions (i.e. title) are presented to user. Possible search engine addition.

## Issues

### Configuration
* Check conf version number 
* Fewer required options, more defaults
* Default download directory (use os to get user home and replace default)

### Logging
* Create a separate logger for file logging. A separate handler/formatter is not enough if we want to create a distinct output (no color? less filler?)
* This may require moving all output filler to output module and creating functions for each output type that is merely fed variables (title, size, etc.)
* Download output is not handled by logging instance -> no output in file log
* File logging should be [rotated](http://stackoverflow.com/questions/24505145/how-to-limit-log-file-size-in-python)

### Code
* Extensive logger.debug use along with command line option to get debug info
* Fewer assumptions, more try except.
* Port to Python 3

### site specifics
* BBC Newshour entry lengths are wrongly listed, making them 'stop' at 69% download
* The Bugle's old [The Times feed](http://podcast.timesonline.co.uk/rss/thebuglemp3.rss) - and maybe iTunes-oriented feeds in general - do not have entry.ids (amongst other things?) Should we target this (these?) and devise alternate ways?
* Soundcloud feeds do not supply file extensions in entry files names so currently files do not get a file extension. Which means that most audio players do not see them. Example: [No such thing as a fish](http://feeds.soundcloud.com/users/soundcloud:users:11400353/sounds.rss?#)

### Specifics
* ~~Test that all required options for each subscription is set - simiar to settings check~~
* Check to see if feed has  changed since last time before processing
* Due to using sets, to-be-removed entries are listed in random order. It doesn't matter in which order they are deleted but it looks kinda sloppy listing them randomly.
* Documentation: Update man file