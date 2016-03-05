> “StrexCorp Synernists Inc., majority shareholder of J.P.’s OJ, Ltd., is recalling all oranges and juices due to…”

> And here there’s just a dark red smudge across the words.

> “StrexCorp apologizes for any inconveniences, disappearances, lethargy, and/or multiplicity you may have experienced.”

> _-- Welcome to Night Vale: Episode 38 - Orange Grove_


### Processing

The processing of each subscription channel needs to deal with two different information sources, the feed and locally stored information (from an earlier feed grab). Then the processing needs to answer two questions for each entry:

1. Do we want the file?
2. Do we already have the file?

While it is possible to run through the feed and locally stored information separately, this will lead to a doubling of effort. Instead we amalgate the information into one combo feed and in so doing, we collapse the decision tree. Since some podcasts keep short memories it is likely that at some point previously downloaded entries will no longer be included in the available feed. We therefore need to store that information locally and to integrate it with the information contained in the feed.

Poca relies on the order of entries in lists to tell which is the more recent. Therefore we add the previously downloaded entries that are no longer in the current feed to the end of the list, assuming that they are older. Should space requirements dictate that there is no longer sufficient space for the new as well as the old files, the latter should be the first to go.

Determining the answer to the first question is simply a matter of adding entries to the wanted list, from more recent to less recent, until the disk space quota would be broken by adding more. As for the second question, we look for the wanted entries in the 'have already' list and download if it isn't there already.
