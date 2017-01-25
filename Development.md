## Planned release ([0.7](https://github.com/brokkr/poca/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.7))
 * ~~Log: Terse logging (skip writing about subscription if nothing has changed) ([issue #32](https://github.com/brokkr/poca/issues/32))~~
 * Email logging: A sensible email logging system ([issue #26](https://github.com/brokkr/poca/issues/26))
 * ~~Style: Investigating Syntastic complaints ([issue #39](https://github.com/brokkr/poca/issues/39))~~
 * ~~Bug fix: Hangs on feeds without entry size info ([issue #40](https://github.com/brokkr/poca/issues/40))~~
 * ~~Bug fix: Crash on entries without enclosures ([issue #41](https://github.com/brokkr/poca/issues/41))~~
 * Various style improvements:
   * Using named tuples for Outcome (https://pythontips.com/2015/06/06/why-should-you-use-namedtuple-instead-of-a-tuple/)
   * ?


## Old releases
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
* See Issues with the enhancement tag for list of _planned_ features in future releases (whether or not they will actually happen is still debatable :-)
* Web service with frontend: Use Firefox's share functionality to share a feed page with poca and it will add the feed to you subscriptions, filling in the blanks with defaults.
* Multiprocess: Afer configuration parsing os done, we create a separate process for parsing and analyzing feeds. This process reports back in the form of little Wanted+Unwatned+Lacking etc. packages to a socket where the main process reads them as they become available or as needed (if it's busy downloading, it'll read the next package when it's done). More than saving time it will remove that little sense of lag there is while poca is checking an unresponsive feed (looking at you soundcloud) and appearing not to do anything. Also it should be an easy way to get feet wet with regards to multiprocess. Only issue is the ability to communicate with this separate process as we will need it to die if main process is terminated (ctrl+c or sys.exit)
* Making it work with other kinds of media, e.g. images from unsplash for wallpaper switching. 
* CLI argument to only update named feed(s)
* Option to download via TOR/proxy? (http://stackoverflow.com/a/2015649)
* Can max_mb be reimplemented? Using reduce?
* Should we insert a routine that purges deleted entries no longer in the feed?

## Site specific issues


## Current stuff
### Config
Config should maybe be turned into it's own module, seeing as it has the capacity to be used more generally as an xml config checker. Or at least that the functionality is distinct enough from the rest of the program. We call config from the script and then never refer to it again, right? On the other hand, it does itself refer to files, output, and plogging. But the functions it uses are rarely shared with the rest of the program (exccept a single files.check_path) so it should be possible to separate it out.

The motivation for doing so is to create a library that can be used by poca (for validating and parsing) as well as a new cli program that can write, read and check the config file so as to free the user from having to muck about with the xml so much. It will still be there - and as easy to read as ever - but e.g. adding a podcast will be easier. 

This supposed program - let's call it pocasub - should have the following features:
 * add: Add a subscription by passing pocasub the feed url. the program will then ask for (confirmation of) the (doc.feed.)title and go through various other common settings.
 * remove: Remove a subscription. Either pass it a title or choose from a keyed list. Delete the xml and remove db and audio files.
 * edit: Change some attribute of a subscription. Either name it or choose from a keyed list.
 * check: Check verbosely that the config file a) is valid XML, b) that the values comply with poca standards and c) that urls actually point to valid feeds. this is basically the standard parse routine that is run on every startup of poca.
 * filtercheck: try out a filter, see what entries are removed from the feed.



