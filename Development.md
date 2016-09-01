## Planned release (0.6)
For 0.6 the following enhancements are planned:
 * Limit by number of files as well as size ([issue #14](/brokkr/poca/issues/14))
 * Ogg file support ([issue #18](/brokkr/poca/issues/18))
 * Basic option to rename files based on various factors ([issue #16](/brokkr/poca/issues/16))

## Old releases
### Release 0.5
* Completed port to Python 3
* Completely revised and simplified stream and log output
* Mp3 tagging reimplemented
* New download function with proper timeouts

### Release 0.4
 * Reduced functionality port to Python3

## Ideas
* See Issues with the enhancement tag for list of _planned_ features in future releases (when or if they will materialise is still being debated :-)
* Web service with frontend: Use Firefox's share functionality to share a feed page with poca and it will add the feed to you subscriptions, filling in the blanks with defaults.
* Working your way through: When a narrative podcast - e.g. Welcome to Night Vale, has a large back archive, you'll want to start at the beginning and work your way through. We need a setting that will give you the first ten episodes and then when you send the signal, it will replace those with the next ten and so forth.
   * The challenge is twofold: Firstly, you're changing the fundamental way we work through feeds, from the top and according to how much / many are allowed. [Though we might be able to simplify matters by just flipping the feed?] Secondly, the tool part really belongs more in the kind og script we're planning for 0.7 to manipulate the config file. 
* Filtering: Some feed mix various content, e.g. short news bulletins and longer news broadcasts. Some kind of filter on the entry, optionally with regexing, would help.
* Making it work with other kinds of media, e.g. images from unsplash for wallpaper switching. 
* CLI argument to only update named feed(s)

## Issues?

### Configuration
* Missing or invalid text in settings can cause crashes ->
  * Check content as well as tag in config?
  * Guess at content as long as url is present?
* User may not realise that default download is on /tmp ->
  * use os to get user home and replace default

### Site specifics
* [The hidden almanac](http://www.hiddenalmanac.com/feed/podcast/) causes the 'Download failed' message on all entries. This is due to either urllib or python3 being rejected as clients by the server. Seems kinda ridiculous and I don't suspect that many adapt this trategy. It does however raise the question if urllib should be retired in favour of something more modern, like requests.
