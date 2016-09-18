### Issues

#### ETAG
There are a number of config changes that should prompt a recheck of the feed regardless of whether etag has changed or not. In other words, reset etag if one of the following:
* max_no is not the same as saved
* filters have changed
* user deletions are detected
* from_the_top status?

The following changes do not necessitate a recheck:
* changes to metadata settings - changes to metadata are applied going forward no retroactively
* change to url - seeing as the old etag will necessarily be wrong for the new feed, a new url will automatically trigger a recheck

Do the old values have any other use than this? Otherwise we can simply stick them in one big object and compare that to the new one? And isn't the simplest solution here just saving all of sub?




### Questions
* Can max_mb be reimplmented? Using reduce?
* Should we insert a routine that purges deleted entries no longer in the feed?


