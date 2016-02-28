> “StrexCorp Synernists Inc., majority shareholder of J.P.’s OJ, Ltd., is recalling all oranges and juices due to…”

> And here there’s just a dark red smudge across the words.

> “StrexCorp apologizes for any inconveniences, disappearances, lethargy, and/or multiplicity you may have experienced.”

> _-- Welcome to Night Vale: Episode 38 - Orange Grove_


### Processing

The processing of each subscription channel needs to deal with two different information sources, the feed and locally stored information (from an earlier feed grab). Then the processing needs to answer two questions for each entry:

1. Do we want the file?
2. Do we already have the file?

While it is possible to run through the feed and locally stored information separately, this will lead to a doubling of effort. Instead we amalgate the information into one combo feed and in so doing, we collapse the decision tree. 

|Before|Explanation|After|
|------|-----------|-----|
|GREEN|Heretofore unknown entries||
|OYELLOW|The entries in use, before and after actions, respectively|NYELLOW|
|ORED|The entries no longer in use, before and after actions, respectively|NRED|

For each channel the BEFORE groups are initialized and populated with stuff from the log and the feeds. This means adding new entries to GREEN and removing missing entries from ORED. For each channel the AFTER groups are rebuilt anew before being written back to the log.

The reasons for removing old entries when they are no longer in the feed is that we may reuse ORED entries if max_bytes has increased. If entries that are no longer in the feed are requested we may end up asking for files that don't exist anymore. Also it keeps the log from growing too fat. The reason for doing it at the start is that it seems logical to separate refreshing entries from the feed from taking action on entries in the feed. Also it means that we might be able to skip out early.

* GREEN is anything in feed not in OYELLOW or ORED. GREEN is a new list.
* BLACK is anything in ORED not in feed. BLACK is a new list attached to channel instance (for testing purposes) but mainly it is subtracted from ORED.

### Actions

Actions are methods used on a single entry in a subscription, i.e. all we know about a single audio file.

Each action encompasses:

1. What file operations to take on an entry (download, delete, none)
2. What group the entry belongs in after file operations: NYELLOW or NRED

Each actions is only relevant to specific groups. 

|Action|File operation|Grouping|
|------|-----|--------------|
|download|Download file into folder|Move entry from GREEN or ORED to NYELLOW|
|discard|None|Move entry from GREEN to NRED|
|delete|Delete file from folder|Move entry from OYELLOW to NRED|
|detain|None|Move entry from OYELLOW to NYELLOW|
|disdain|None|Move entry from ORED to NRED|

Instead of the current unified operation on all entries (the 'lemons' group) we will serialize operations, performing actions on GREEN first, then OYELLOW and finally ORED. This means for example that we will try to sate the channel's appetite with green first. If there is still room, then we take from the OYELLOW group etc. There should be nothing about later groups that would change what we decide to do with prior groups. 

The advantages to this approach is 
* that it makes the decision making process for each entry simpler, all decisions being either or. 
* It cuts down on the number of groupings and so makes the code less impenetrable
* It's easier to understand

The disadvantages are
* It makes for two layers of 'are we done yet' decision makings: One at the entry level and one at the group level
* It might make keeping the entries in the correct order trickier. I'll certainly need to check to ensure that we are getting the latest podcasts as well as the correct number.

|Group|Need to know|Possible actions|
|-----|------------|----------------|
|GREEN|Size restrictions|**download** or **discard**|
|OYELLOW|Size restrictions, status|**delete** or **detain**|
|ORED|Size restrictions, status|**disdain** or **download**|

We no longer check for flags or changes before we process ORED. We simply proceed to it if necessary. 'reconfigure' / 'restart' is still needed to delete logs and files but nothing else.

### Process

To move efficiently through the GROUPs we will need to ascertain if we can skip out early.

* If we are full after GREEN, all elements in OYELLOW are to be _deleted_, all elements in ORED are to be _disdained_
* If we are not full after GREEN, we move on to OYELLOW
* If we are full after OYELLOW, all elements in ORED are to be _disdained_
* If we are not full after OYELLOW (and we either want to reconfigure or just keep things simple), we move on to ORED

This leaves open the question if we start file operations concurrently with analysis (one group or one entry at a time) or if we figure out what we want first, adding entries to an actions list and then deal with them after analysis is done.

##### Concurrent Operations

* If a file fails, we can substitute another
* Less chance of DB getting out of step with realities
* No more groups

##### Final Step Operations

* Allows for more sensible presentation to the user (here's what we're going to do)
* Cleaner separation in code
* Seems more 'correct': Think first, act later

Variations on final step:

* Check for file but don't download (See: http://stackoverflow.com/questions/20387246/checking-file-exists-before-download-using-head)
* WHILE operation: If any of the chosen fail, we go through the discarded until EITHER there are no more discarded OR we are sated.

##### Verdict
'One group at a time'-operations. Test both variations to see which is neater and/or safer. 

### Python objects
Each subscription is an instance of the Channel class. The class will have all the groupings (GREEN, OYELLOW, ORED, NYELLOW, NRED) attached. Whatever data is logged will not be ressurected wholesale but channeled into the apropriate objects and channeled back into an appropriate form for storage. 

Alternatively, we create two sub-classes, one OLD, one NEW, and simply use the color terms for the objects therein. GREEN is just attached to the main instance. E.g.

    mchannel = poco.Channel(entry_from_subscription_list)
    mchannel.old = poco.Old(entry_from_subscription_list)

    print mchannel.old.YELLOW

    mchannel.new = poco.New()

This will facilitate storing the `new` object and ressurecting it as `old` in a single line.

The single entry actions should be internal methods of the Channel class, where the file actions may be farmed out to a separate module to keep things clean. The remaining code should either all be in init or be divided into step methods. These can then be aggregated into supermethods:

* **init**: Create a 'hollow' instance, update with logs
* **update**: Update with feeds
* **upgrade**: Run the groups as detailed above. We may need to create either a general group method or specific green/yellow/red upgrade methods. Probably start with the latter option for testing and then simplify into the former.
