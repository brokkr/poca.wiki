## Before 0.3
* ~~Ensure that all output goes through output.Out class (no print)~~
* ~~Consistent Exit() behaviour and error reporting~~
* ~~Default configuration file is written from python string rather than copied from (presumed) location in file system.~~

## Timeline
* 0.3: Push to master branch of new architecture. Basic functionality supported (i.e. no metadata manipulation, basic silent and non-silent downloads)
* 0.3.1: Nicer output, possibly colors
* 0.3.2: Debug output option, awareness of info-error-critical levels
* 0.3.3: Reimplement file logger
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

### Code
* Extensive logger.debug use along with command line option to get debug info
* Fewer assumptions, more try except.
* Port to Python 3

### Specifics
* Test that all required options for each subscription is set - simiar to settings check
* Check to see if feed has  changed since last time before processing
* Due to using sets, to-be-removed entries are listed in random order. It doesn't matter in which order they are deleted but it looks kinda sloppy listing them randomly.
* Documentation: Update man file