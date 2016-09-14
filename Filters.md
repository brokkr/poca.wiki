Currently we aren't tracking anything other than the episodes that are currently on file. jar.lst and jar.dic don't know what came before, only the present set of episodes.

If we are to accept user deletions we need to keep track of (user?) deleted files so they are not re-downloaded or cause trouble.

One way to do that would be to add a del_lst and del_dic to jar in parallel to lst and dic.

How do we avoid them? One way to view it would be as yet another filter on the combo.lst. Before any other filters (? how would this interfere with from_the_top?) we simply remove those that are in jar.del_lst.

Pro:
 * Should be fairly easy to do. Use the same lambda method as with other filters.
 * Can be communicated to user in similar fashion to automatic deletions. Just add a 'manual deletions' line.

Con:
 * Interference with special modes like from_the_top. What happens if the user decided to remove the old episodes manually? Maybe we just apply the batch filter first? 
    * Or allow progress by deleting old episodes? That would be kinda cool: You prompt poca to download new episodes by deleting the old ones. That way you don't have to run the command line. 
 * DB would grow over time as we never get rid of deleted entries. 
    * Unless we also insert a routine that purges deleted entries no longer in the feed...
 * We would need an entirely new routine that checked whether jar.lst files were actually there and if not moved them from jar.lst to jar.del_lst. 
    * On the plus side this would add to the hardiness of the program in general.

### Questions
* Should filters be the only way we get from Combo to Wanted? In other words should we fuse Wanted with Filtered. The price would be to abandon max_mb as that cannot be implemented as a filter. (Or can it? Maybe with reduce?) The gain would be some much needed simplification.
* Should we abandon the database-approach altogether? That way it's not a problem if the user removes files, we simply take note of the files that are in the folder, rather than those we expect to be there. But that would mean re-downloading old episodes wouldn't it? If the filter tells poca to ignore older than cutoff, but there are no restrictions on the number of episodes it would simply re-get everything since cut-off. 
   * Using jar.lst we can construct jar.del_lst and use that as a filter.
   * Using jar.dic we can keep track of known episodes even if we rename them.
   * Any other advantages? 

