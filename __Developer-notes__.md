_Notes to self on strange-seeming development choices, a.k.a. This is Why You Did That Stupid Thing_

## Processing

The processing of each subscription channel needs to deal with two different information sources, the feed and locally stored information (from an earlier feed grab). Then the processing needs to answer two questions for each entry:

1. Do we want the file?
2. Do we already have the file?

While it is possible to run through the feed and locally stored information separately, this will lead to a doubling of effort. Instead we amalgate the information into one combo feed and in so doing, we collapse the decision tree. Since some podcasts keep short memories it is likely that at some point previously downloaded entries will no longer be included in the available feed. We therefore need to store that information locally and to integrate it with the information contained in the feed.

Poca relies on the order of entries in lists to tell which is the more recent. Therefore we add the previously downloaded entries that are no longer in the current feed to the end of the list, assuming that they are older. Should space requirements dictate that there is no longer sufficient space for the new as well as the old files, the latter should be the first to go.

Determining the answer to the first question is simply a matter of adding entries to the wanted list, from more recent to less recent, until the disk space quota would be broken by adding more. As for the second question, we look for the wanted entries in the 'have already' list and download if it isn't there already.

## Wantedindex
Originally poca created a new history file every time new files were downloaded. This wasn't optimal seeing as a crash or disconnect would mean that the pre-existing files would then be purged from the database (as they came later in the list and would only get added once the downloads were finished. Which would never happen in case the program got interrupted.

Therefore, rather than creating a new history file, we work with the old one, removing old entries and inserting new ones in the correct place. This 'correct place' is the entry's place - or index - in the Wanted.lst. This will insert newer files before older ones. 

#### Example 1
Suppose the history contains two old files (jar.lst[0] and jar.lst[1]) but the wanted.lst has a new file (wanted.lst[0]) and has the two older files at wanted.lst[1] and wanted.lst[2] respectively. The new file will get _inserted_ in jar.lst at it's wanted index, i.e. 0. This will push the old files in jar.lst to the same index position as in wanted. 

Suppose further that the user has increased the max_number so that now the sub has room for 4 episodes. This will get us a further older episode with a wanted index number of 3. When this is downloaded it will then get inserted in jar.lst at position 3 - i.e. after the old episodes which are now at 1 and 2, respectively.

#### Example 2
Take the same case but now there are two new episodes. However, now the first download fails. This is a problem because the wanted index is now out of joint: The second file's wanted index is 1. Inserting this file at 1 would push it in between the two old files, i.e. not in the order the episodes actually have been published. Therefore we count the number of failed downloads and subtract this number from every wantedindex. As there can be no failures before the first download it does not affect it. The second download will get it's index reduced by 1 so it's 0. Inserting it at index 0 puts it rightly first, before the old files.

Note that none of this affect the index of the files already in the history file as they are not re-written but simply remain in place.

## Error catching rules
* ALL errors in config are fatal. We abort the whole operation.
* ALL errors in subupdate are fatal to the subscription. This includes issues with jars, handling xml, feedparser issues AND http status codes 4xx/5xx. The sub is marked as failed and will be discarded by poca.
* NO errors in subupgrade are considered fatal to the subscription. This includes
  * Errors removing files
  * Errors downloading files
  * Errors tagging files
  * Errors saving databases
* We note ALL failures from subupgrade, either in stream (verbose) or after_stream (normal mode)
* This means ALL file failure for a subscription will be noted and reported. 
  * If we cannot save to a subdir and we have 7 new files, we will attempt 7 downloads, fail 7 times and report 7 failures. If we cannot save to the jar, we will attempt to save 8 times (once for each download, once for the sub) and get 8 failure messages.
* Side effects:
  * Removal failures mean that we will get more files than allowed for by max_no. Over time this can build up if no files can be deleted as we will keep intending to remove AND download new files all the while failing to remove but  succeding at downloading.
  * Persistent download failures will lead to the other extreme where we remove all old files to make room for new ones but never get any.
  * Persistent tagging failures are more benign in that it will simply lead to no changes to the files. The user will know this and hopefully be able to fix it.
  * Persistent database saving failures after a supposed inability to save :
    * Any files in the db will eventually be removed but we will be unable to note their removal. Thus they will be seen as user deleted. We will be unable to note this either so the user deletion notice will come up time and again.
    * We will be unable to note any new downloaded files so they will reside on the disk without us knowing about them. The result will be a) a pileup and b) repeated downloading and overwriting as the same file is downloaded at each run until it is no longer in the current batch.
    * None of this is likely to happen as reading from and saving to jar is tested for at the subupdate stage

## Not This Time Round
Some things should be (ought to be) done differently but will not be changed partly because I'm lazy, partly because of IIABDFI. Next project will be different.
* Sqlite, not pickle. We should not use pickle because it's unsafe and yadi yadi yadi. Next project we will use a real db, not a fake one.
* JSON, not XML. Well, maybe. Depends on requirements. But JSON is probably the future. Well, present.
* Created with Unit tests in mind? All tests are curretly manual. It may or may not be beneficial to write the core program with unit tests in mind so we can be sure we aren't breaking anything.
* Figure out the correct way to pass on Errors, don't create your own custom solution.
* Think modules independently of your own use. Can we make APIs that are clean and intuitive? Modules that are potentially useful to others.
* Conventions, conventions, conventions.

## Far out ideas
See Issues with the enhancement tag for list of _planned_ features in future releases (whether or not they will actually happen is still debatable :-)
* Web service with frontend: Use Firefox's share functionality to share a feed page with poca and it will add the feed to you subscriptions, filling in the blanks with defaults.
* Making it work with other kinds of media, e.g. images from unsplash for wallpaper switching. 
* CLI argument to only update named feed(s)
* Option to download via TOR/proxy? (http://stackoverflow.com/a/2015649)
* Can max_mb be reimplemented? Using reduce?
* Should we insert a routine that purges deleted entries no longer in the feed?

