# Failure policy

I.e. what failures should result in given their severity and the level at which they occur.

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

# Issues and examples
* #137 and #123: Filters weren't working, the error was caught but overwritten in the Wanted class. So at the SubUpdate level it looked like everything had gone peachy.
