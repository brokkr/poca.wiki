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

