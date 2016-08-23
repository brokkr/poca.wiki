## Planned releases
* 0.5: Complete port to Python 3, revised cli and log output, mp3 tagging reimplemented

## Possible features
* See Issues with the enhancement tag for list of _planned_ features in future releases (when or if they materialise is still being debated :-)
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

### site specifics
* BBC Newshour entry lengths are wrongly listed, making them 'stop' at 69% download
* The Bugle's old [The Times feed](http://podcast.timesonline.co.uk/rss/thebuglemp3.rss) - and maybe iTunes-oriented feeds in general - do not have entry.ids (amongst other things?) Should we target this (these?) and devise alternate ways?
* ~~Soundcloud feeds do not supply file extensions in entry files names so currently files do not get a file extension. Which means that most audio players do not see them. Example: [No such thing as a fish](http://feeds.soundcloud.com/users/soundcloud:users:11400353/sounds.rss?#) ~~
* [The hidden almanac](http://www.hiddenalmanac.com/feed/podcast/) causes the 'something went wrong' message to show. Investigate.

### Specifics
* Due to using sets, to-be-removed entries are listed in random order. It doesn't matter in which order they are deleted but it looks kinda sloppy listing them randomly.
