### Notes

* 1 man for poca-subscribe needs stats added

* 2 readme needs cropping from rst

* 3 index needs (?) links section + reqs: unicode-capable terminal recommended + uninstall

* 4 ?

* 5 setup.py, about.py needs version update (and category: beta updated)
  "Development Status :: 5 - Production/Stable"

* remove old betas from pypi
* remove beta tags from github
* move/clean out wiki pages


### stuff

This is an attempt to list all the error tests we run throughout the course of the program. The point is to get some overview and aid in making the error testing ([#83](https://github.com/brokkr/poca/issues/83), [#57](https://github.com/brokkr/poca/issues/57)) and messaging more consistent.

### Poca
#### Non-fatal
* Sub instances missing title/url: We filter these out from the beginning without letting the user know. (?)

### Subupdate

#### Fatal
* files.check_path: If we can't write to the subscription directory, we cannot use the sub. Fatal.
* merge: If we cannot merge the subscription settings with the defaults, something's amiss. Fatal.
* history.get_subjar: jar is read or created (as an object, not file). Creation shoulld never fail. If we cannot read the jar we cannot know how far we've come. Fatal.
* check_jar: saves jar after removing and marking entries that have been user deleted. If we cannot save jar, we should not waste time downloading files we cannot mark as downloaded. Fatal.
* feed.set_entries: If we are unable to get entries from doc, thsi counts as a fatal error. If the feed is empty (e.g. because it's not really an atom/rss feed) we do not get errors. But if we do have entries that have neither id nor enclosures attributes (or are missing enclosures children or the children have no 'href' keys) we get Attribu/KeyErrors and these should be treated as fatal because then we don't know where to look for files.

#### Non-fatal
* image: we look for the url for a feed cover image. If we don't find any we silently gloss over it.

#### Semi-fatal
* All feed.status errors (4xx, 5xx) will result in returning and eventually getting subdata discarded.
* feed is largely insured against fatal error due to extensive use of getattr

### Subupgrade
#### Fatal
* remove/files.delete_file: If we're unable to remove the file from the disk, we cannot honour the promise we give the user about maintaining order. We don't want to only download and not clean up. Fatal.
* acquire (if ourcome.success is None): None from acquire (really, files.download_file) means that keyboard interrupt was intercepted. This should obviously abort as fast as possible.

#### Non-fatal jar
* jar.save (after removing unwanted): At this point we have already removed the file and cannot bring it back. Thus deeming a failure to save to db fatal does not help much. It will not bring the db and the disk into concordance. Worst case scenario: On the next run the file is 'discovered' to have been userdeleted and an attempt to save this to db is made.
* jar.save (after add to jar): Pretty much same as above. We can bring about agreement but only by removing the file we just downloaded. This seems like a dumb solution. We notify user and hope they can fix. Worsdt case scenario: We redownload the same file(s) again and again, overwriting old copies.
* jar.save (new etag/modified/sub): Saving these is only a QoL feature so a failure here is by no means fatal. Worst-case scenario: We run a needless parse on next run. 
* Neither of the above three cases are likely. If there are issues with saving to jar, we would in all likelihood have detected it during the subupdate check_jar method - which would have aborted the subdata. AFAICT this would require user intervention (removing permissions, chaing ownership) AFTER check_jar has run. This is a small window to do something really strange.

#### Non-fatal other
* acquire: A download failure on a single file will not result in a fatal error. The reasoning is that we can easily handle downloading around a single bad entry and satisfy user demand for media. Should the file in question come online later, worst case scenario is we will discard an 'unused' file a little too early.
* files.download_img_file: A failure to download the cover image file is not a fatal error. 

