## Planned release ([1.0](https://github.com/brokkr/poca/issues?q=is%3Aopen+is%3Aissue+milestone%3A1.0))
 * Added file renaming options ([#18](https://github.com/brokkr/poca/issues/16))
 * More consistent output in normal and verbose mode
 * audiosearch api removed again due to service closure ([#87](https://github.com/brokkr/poca/issues/87))
 * Bugfixes, quibbles and niggles aplenty

## Releases
### Version [0.9](https://github.com/brokkr/poca/issues?q=is%3Aclosed+is%3Aissue+milestone%3A0.9)
 * 'Artificial' track numbers ([issue #43](https://github.com/brokkr/poca/issues/43))
 * Support for tagging with other formats than mp3: Ogg, opus, mp4, flac, ... ([issue #18](https://github.com/brokkr/poca/issues/18))
 * Reintroduced support for id3v2.3
 * poca-subscribe search: Seach for shows with audiosearch's api
 * 'Preview' feed in poca-subscribe's add command ([issue #55](https://github.com/brokkr/poca/issues/55))
 * Multithreading support with option for concurrent downloads as well as concurrent updates ([issue #45](https://github.com/brokkr/poca/issues/45))
 * Subscription URLs are automatically updated when feeds move (HTTP status code 301)
 * New dependency: Using `requests` library for download due to downloading in threads (urllib says no)

### Version [0.8](https://github.com/brokkr/poca/issues?q=is%3Aclosed+is%3Aissue+milestone%3A0.8)
 * Greatly simplified configuration parsing with lxml (new dependency)
 * System defaults in case of missing or bad config and user set global subscription defaults, like setting  max_number to 3 unless overridden on a sub-specific basis.
 * poca-subscribe is a new cli tool to manage subscriptions

### Version [0.7](https://github.com/brokkr/poca/issues?q=is%3Aclosed+is%3Aissue+milestone%3A0.7)
 * Log: Terse logging (skip writing about subscription if nothing has changed) ([issue #32](https://github.com/brokkr/poca/issues/32))
 * Email logging: A sensible email logging system ([issue #26](https://github.com/brokkr/poca/issues/26))
 * Style: Investigating Syntastic complaints ([issue #39](https://github.com/brokkr/poca/issues/39))
 * Bug fix: Hangs on feeds without entry size info ([issue #40](https://github.com/brokkr/poca/issues/40))
 * Bug fix: Crash on entries without enclosures ([issue #41](https://github.com/brokkr/poca/issues/41))
 * Style: Using named tuples for Outcome (https://pythontips.com/2015/06/06/why-should-you-use-namedtuple-instead-of-a-tuple/)

### Version [0.6](https://github.com/brokkr/poca/issues?q=is%3Aclosed+is%3Aissue+milestone%3A0.6)
 * Limit by number of files ([issue #14](/brokkr/poca/issues/14))
 * Filter entries ([issue #29](/brokkr/poca/issues/29))
 * From the top: Option to start podcast from the beginning ([issue #28](/brokkr/poca/issues/28))
 * Cover.jpg: Download cover image from feed ([issue #25](/brokkr/poca/issues/25))
 * Testing for unicode exceptions in feed treatment and mp3 metadata ([issue #17](/brokkr/poca/issues/17))
 * `max_mb` has been deprecated in favour of `max_number`
 * Spoofed `useragent` introduced as fallback if urllib is denied

### Version 0.5
* Completed port to Python 3
* Completely revised and simplified stream and log output
* Mp3 tagging reimplemented
* New download function with proper timeouts

### Release 0.4
 * Reduced functionality port to Python3

## Far out ideas
See Issues with the enhancement tag for list of _planned_ features in future releases (whether or not they will actually happen is still debatable :-)
* Web service with frontend: Use Firefox's share functionality to share a feed page with poca and it will add the feed to you subscriptions, filling in the blanks with defaults.
* Making it work with other kinds of media, e.g. images from unsplash for wallpaper switching. 
* CLI argument to only update named feed(s)
* Option to download via TOR/proxy? (http://stackoverflow.com/a/2015649)
* Can max_mb be reimplemented? Using reduce?
* Should we insert a routine that purges deleted entries no longer in the feed?

## Not This Time Round
Some things should be (ought to be) done differently but will not be changed partly because I'm lazy, partly because of IIABDFI. Next project will be different.
* Sqlite, not pickle. We should not use pickle because it's unsafe and yadi yadi yadi. Next project we will use a real db, not a fake one.
* JSON, not XML. Well, maybe. Depends on requirements. But JSON is probably the future. Well, present.
* Created with Unit tests in mind? All tests are curretly manual. It may or may not be beneficial to write the core program with unit tests in mind so we can be sure we aren't breaking anything.
* Figure out the correct way to pass on Errors, don't create your own custom solution.
* Think modules independently of your own use. Can we make APIs that are clean and intuitive? Modules that are potentially useful to others.
* Conventions, conventions, conventions.

## Site specific issues
* Nothing at the moment :-)

## Output
#### Is the email/file logger still working correctly?
I just kinda dumped it back in there. testing required.

#### Does single-threaded work as assumed? Does it output correctly with verbose?
?

#### Needed: Harmonizing the way we hand information to output functions and the way it is processed.




