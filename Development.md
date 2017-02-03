## Planned release ([0.7](https://github.com/brokkr/poca/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.7))
 * ~~Log: Terse logging (skip writing about subscription if nothing has changed) ([issue #32](https://github.com/brokkr/poca/issues/32))~~
 * Email logging: A sensible email logging system ([issue #26](https://github.com/brokkr/poca/issues/26))
 * ~~Style: Investigating Syntastic complaints ([issue #39](https://github.com/brokkr/poca/issues/39))~~
 * ~~Bug fix: Hangs on feeds without entry size info ([issue #40](https://github.com/brokkr/poca/issues/40))~~
 * ~~Bug fix: Crash on entries without enclosures ([issue #41](https://github.com/brokkr/poca/issues/41))~~
 * ~~Style: Using named tuples for Outcome (https://pythontips.com/2015/06/06/why-should-you-use-namedtuple-instead-of-a-tuple/)~~
 * Filters: Add per-day-quota filter ([issue #26](https://github.com/brokkr/poca/issues/46))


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
See Issues with the enhancement tag for list of _planned_ features in future releases (whether or not they will actually happen is still debatable :-)
* Web service with frontend: Use Firefox's share functionality to share a feed page with poca and it will add the feed to you subscriptions, filling in the blanks with defaults.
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

### Email logger
Reasons for one-entry-one-email issue:
 * ~~MemoryHandler flushes after each entry~~
    * ~~Memoryhandler's cache is filled and so it gets flushed~~
    * ~~Memoryhandler doesn't get the correct flushlevel and so flushes on simple INFO-level entries~~
    * ~~flushonclose is triggered for each entry because somehow it is closed and reopened several times? (Note that you get an email for each entry not for each subscription)~~
 * ~~Somehow SmtpHandler is assigned directly to logger~~
 * Flushing the entries (once) results in one email per entry. This is probably why the author builds an alternative handler in the stackoverflow response.
 
We should test for each of these cases for isolate the error. Also
 * Assign different target (stream logger) to see if the same thing happens

Note:
 * When we explicitly flushed the cache, nothing was sent. This seems to imply that the cache had already been emptied - which counts against the SmtpHandler being independently assigned to logger.
 * See also: http://stackoverflow.com/questions/1610845/collate-output-in-python-logging-memoryhandler-with-smtphandler

Mode of operation issues:
 * This way we get an email for every time a session encounters errors. So if there is a malfunctioning connection we end up with an email an hour. Sad!
 * There is currently no way to turn it on/off for individual subs (Newshour comes out twice a day. I don't need emails telling me this)
   * Which begs the question: Are we missing a filter? I can filter NH if I know the hour they put out new episodes but they have changed in the past and left me with an empty feed. Also they're not that punctual so it can vary. Could we be looking for something along the lines of: On any given day, download X episodes, then no more before the next day? Like a quota thing? The downside to that implementation is that it somewhat arbitrarily grabs the first entry after midnight where you might prefer the noon-ish one? An alternative would be to relax the pubdate filter to accept either a range or a list. Quotas are nice and simple, though, if you don't want to dig into the feed. Also: Some feeds simply disregard the hour of pubdate (the only explanation for newshour putting out multiple episodes with the same 00:00 pubdate on the same day). Quotas would be a nice way to circumvent such BS.

 * There is still no way to collect errors so we can react to error patterns.

