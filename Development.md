## Planned releases
* 0.3.1: Revised output handling, debug output option, awareness of info-error-critical levels
* 0.4: ID3 tagging reimplemented using [mutagen](https://github.com/brokkr/poca/wiki/Unicode-and-metadata). 

## Possible features
* Maximum can be specified as space and/or number of episodes or left out entirely.
* Support for .ogg and other formats
Subscription editing via the command line. Default suggestions (i.e. title) are presented to user. 
* Podcast search engine inclusion: Add new subscription from the command line by searching for the title. 
* Renaming files from tags and/or podcast metadata.
* Web service with frontend: Use Firefox's share functionality to share a feed page with poca and it will add the feed to you subscriptions, filling in the blanks with defaults.
* Working your way through: When a narrative podcast - e.g. Welcome to Night Vale, has a large back archive, you'll want to start at the beginning and work your way through. We need a setting that will give you the first ten episodes and then when you send the signal, it will replace those with the next ten and so forth.
* Filtering: Some feed mix various content, e.g. short news bulletins and longer news broadcasts. Some kind of filter on the entry, optionally with regexing, would help.
* Making it work with other kinds of media, e.g. images from unsplash for wallpaper switching. 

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
* This may require moving all output filler to output module and creating functions for each output type that is merely fed variables (title, size, etc.). See [this page](https://github.com/brokkr/poca/wiki/Output) for how that would work.
* Download output is not handled by logging instance -> no output in file log
* File logging should be [rotated](http://stackoverflow.com/questions/24505145/how-to-limit-log-file-size-in-python)

### Code
* Extensive logger.debug use along with command line option to get debug info
* ~~Fewer assumptions, more try except.~~
* ~~Port to Python 3~~

### Download
* Download needs to fokcus more on functionality and less on presentation. User needs to know download is jappening but more important is that failed downloads aren't allowed to bog down system or confuse the db.
* 'if not buffer: break' means that we will abandon any downloads that time out withut getting anything in the buffer and move on to the next one. The halfdownloaded file will be accepted as a legitimate and complete file. 
* Requirements for a new downloader:
  * Simpler: The current is a bit complicated
  * Output to logger: The current presents it's own separate output.
  * Progress: maybe we don't need a progress meter - just some way to tell that the download is alive and happening. A 'graphical' meter, gradually filling up may actually work better than the 'overwrite the old line' approach. Maybe something like [##########] graually extending from left to right? Problem: logging can't output anything but compelte lines. Solution: Drop the streamhandler and revert to print. Create your own output class and attempt the attach to logger idea so it's omnipresent. That would also solve the problem of discrimnating between stream and file.
  * Distinguish between "file doesn't exist" and "file exists but we can't get at it due to network problems". If it's the former, skip it and move on (or reëvaluate the wanted list?) If it's the latter 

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