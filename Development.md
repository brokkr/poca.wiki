## Planned release ([0.9](https://github.com/brokkr/poca/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.8))
 * ~~'Artificial' track numbers~~ ([issue #43](https://github.com/brokkr/poca/issues/43))
 * ~~Support for tagging with other formats than mp3: Ogg, opus, mp4, flac, ...~~ ([issue #18](https://github.com/brokkr/poca/issues/18))
 * ~~Reintroduced support for id3v2.3~~
 * ~~'Preview' feed in poca-subscribe's add command~~
 * Multithreading support

## Old releases
### Version [0.8](https://github.com/brokkr/poca/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.8)
 * Greatly simplified configuration parsing with lxml (new dependency)
 * System defaults in case of missing or bad config and user set global subscription defaults, like setting  max_number to 3 unless overridden on a sub-specific basis.
 * poca-subscribe is a new cli tool to manage subscriptions

### Version [0.7](https://github.com/brokkr/poca/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.7)
 * Log: Terse logging (skip writing about subscription if nothing has changed) ([issue #32](https://github.com/brokkr/poca/issues/32))
 * Email logging: A sensible email logging system ([issue #26](https://github.com/brokkr/poca/issues/26))
 * Style: Investigating Syntastic complaints ([issue #39](https://github.com/brokkr/poca/issues/39))
 * Bug fix: Hangs on feeds without entry size info ([issue #40](https://github.com/brokkr/poca/issues/40))
 * Bug fix: Crash on entries without enclosures ([issue #41](https://github.com/brokkr/poca/issues/41))
 * Style: Using named tuples for Outcome (https://pythontips.com/2015/06/06/why-should-you-use-namedtuple-instead-of-a-tuple/)

### Version [0.6](https://github.com/brokkr/poca/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.6)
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

## Site specific issues
* Nothing at the moment :-)

## To Do
* ~~Test config-parsing and unicode ([issue #56](https://github.com/brokkr/poca/issues/56))~~
* ~~Expand poca-subscribe list with state, maxnumber, from-the-top~~
* ~~Break poca-subscribe~~
* ~~Break config parsing~~
* ~~Check feed failure logging ([issue #48](https://github.com/brokkr/poca/issues/48))~~
* ~~Check if email logging still works~~
* ~~Backup current config and test upgrade path a couple of times ([issue #49](https://github.com/brokkr/poca/issues/49))~~
* ~~Check if bad id3 tags are truly skipped~~
* ~~Add poca-search id/secret to default config tree and xmlconf~~
* ~~Add helpful instructions on poca-subscribe search~~
* ~~Break poca-subscribe search~~
* ~~Filenames~~
* ~~also test if Material VB Player respects track numbers~~
* ~~Default should be single-threaded downloads. User can call for multiple concurrent threads by using the -t [threads] flag.~~
* What to do with single entry errors
* Are we catching mid-download failures?
* Keyboard interrupt?
* Email handler
* is single/multi-threaded processing working properly with output, logs, files, db, etc.?


### Multithreading specifics
Currently it seems that both subupdates and subupgrades work. The latter wait (while) until there is something in the queue and then start up up to four download threads.
However:
 * Subupdate threads do not output anythin, neither does poca. The latter hands the queue over to subupgrade. I'ts up to subupgrade to get the member from the queue and detect aything amiss with the one it gets. the thread immediately outputs either errors or plans.
* Any individual entry errors are detected and output during the instantiation of SubUpgrade
* Summary output is made at the end of SubUpgrade

To consider:
 * Do we need separate kinds of output between multithreaded downloads and singlethreaded?
 * Can we make a clean separation?
 * If we need it, can we 'reuse' summary output as multi-output?
 * Do we let SubUpgrade make all the calls to output or do we need to put it in an output queue and let poca handle it

I think the most useful thing would be to only print plans and not actual file operations. Plans has the advantage that it's output is easily parsed even when the lines are scrolling furiously. Ideally we only output them once (if) the file operations complete succesfully.

