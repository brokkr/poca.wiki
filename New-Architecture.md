Instead of amalgating all the various element types into one big pile and the figure out what to do with the constituent pieces, we treat GREEN, YELLOW and RED separately, in that order. This means some duplication of effort but much simpler objects.

Instead of all the cirusfruits we operation with three before and three after **groups**:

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
|disown|None|Move entry from ORED to BLACK|

disown is new. We go through the OREDs and if the entry is no longer in the feed we disown it, meaning we exclude it from going into NRED. 
