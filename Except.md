
## Config
#### Paths
Checks in place:
* files.check_path: config_dir, db_dir
* file.write_file: config_file

Not checking for:
* Is each individual db file accessible (we rely on the parent firectory being accessible)
* Is the log file accessible (we rely on the parent firectory being accessible)

#### XML
* ElementTree.parse(...).getroot()
* xml_root.find('settings') (is None)
* settings: missing_required
* xml_root.find('subscriptions') (is None)
* sub: missing_required

Not checking for:
* contents of the settings
  * Is is empty?
  * Is it valid?

## Channel
* files.check_path(sub_dir)
* feed: [TypeError](https://github.com/kurtmckee/feedparser/issues/30#issuecomment-183714444)
* feed: doc.feed not empty? 


Not checking for:
* We get outcome but do not investigate it when saving jar file the first time
* pickle.load(f) can result in UnpicklingError if used on a non-pickle file
* 

