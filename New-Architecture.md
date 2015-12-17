Instead of amalgating all the various element types into one big pile and the figure out what to do with the constituent pieces, we treat GREEN, YELLOW and RED separately, in that order. This means some duplication of effort but much simpler objects.

Instead of all the cirusfruits we operate with three before and three after **groups**:

|Before|Explanation|After|
|------|-----------|-----|
|GREEN|Heretofore unknown entries||
|OYELLOW|The entries in use, before and after actions, respectively|NYELLOW|
|ORED|The entries no longer in use, before and after actions, respectively|NRED|
||Old entries no longer in feed|BLACK|

For each channel the BEFORE groups are initialized and populated with stuff from the log and the feeds. For each channel the AFTER groups are rebuilt anew before being written back to the log.

Then we go through them one after another, first GREEN, then OYELLOW, and finally ORED, deciding what action to take. This means

1. What file operations to take on an entry (download, delete, none)
2. What group the entry belongs in after file operations: NYELLOW, NRED or BLACK

The **action** and **group** are linked thus:

|Action|File operation|Grouping|
|------|-----|--------------|
|download|Download file into folder|Move entry from GREEN or ORED to NYELLOW|
|discard|None|Move entry from GREEN to NRED|
|delete|Delete file from folder|Move entry from OYELLOW to NRED|
|detain|None|Move entry from OYELLOW to NYELLOW|
|disdain|None|Move entry from ORED to NRED|
|disown|None|Move entry from ORED to BLACK|

disown is new. We go through the OREDs and if the entry is no longer in the feed we disown it, meaning we exclude it from going into NRED. 

***

EDIT: Maybe this really belongs in initialization stage? When we update the logs with results from feeds, we usually just add to GREEN, but really this is no different, we just subtract from RED instead. 

Pro: 
* Actions for ORED becomes an either/or as with the others. 
* More logical (see above)
* We can let go of pseudo-group BLACK (pseudo because we don't really do anything we with the elements, we simply leave them to a side)
* We can skip processing ORED if we're full after OYELLOW (or GREEN)

Con:
* I kinda liked the symmetry of GREEN/BLACK...

***

The current unified operation on all entries (the 'lemons' group) we will serialize operations, performing actions on GREEN first, then OYELLOW and finally ORED. This means for example that we will try to sate the channel's appetite with green first. If there is still room, then we take from the OYELLOW group etc. There should be nothing about later groups that would change what we decide to do with prior groups.

This means that for each groups some actions are possible:

|Group|Need to know|Possible actions|
|-----|------------|----------------|
|GREEN|Size restrictions|**download**, **discard**|
|OYELLOW|Size restrictions|**delete**, **detain**|
|ORED|Reconfigure flag, Size restrictions|**disdain**, **download**, (**disown**)|

To keep things simple we might just cut the reconfigure flag and check to see if there is room for more, regardless of the user's instructions?

To move efficiently through the GROUPs we will need to ascertain if we can skip out early.

* If we are full after GREEN, all elements in OYELLOW are to be _deleted_, all elements in ORED are to be _disdained_
* If we are not full after GREEN, we move on to OYELLOW
* If we are full after OYELLOW, all elements in ORED are to be _disdained_
* If we are not full after OYELLOW (and we either want to reconfigure or just keep things simple), we move on to ORED

***
QUESTION: Do we start file operations concurrently with analysis (one group or one entry at a time) or do we add both file operations sets into a list, then deal with them after analysis is done?

PRO Concurrent Operations:

* If a file fails, we can substitute another
* Less chance of DB getting out of step with realities
* No more groups

PRO Final Step Operations:

* Allows for more sensible presentation to the user (here's what we're going to do)
* Cleaner separation in code
* Seems more 'correct': Think first, act later

Alternatively: Check for file but don't download
See: http://stackoverflow.com/questions/20387246/checking-file-exists-before-download-using-head

***

