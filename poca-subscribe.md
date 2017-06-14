## Help
```

usage: poca-subscribe [-h] [-c CONFIG] {add,delete,list,toggle} ...

poca-subscribe 0.8 : A subscription management tool for poca

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Use alternate config directory

commands:
  'poca-subscribe command --help' for futher information

  {add,delete,list,toggle}
    add                 Add a new subscription interactively
    delete              Remove subscription, delete files
    list                List current subscriptions
    toggle              Set state of current subscriptions
```

## Commands

### add
Add a subscription. `add` starts up a step-by-step setup assistant that allows you to enter a title, url, max_number setting etc. Once completed, the resulting subscription is added to your poca.xml. Does not at the moment allow for metadata and filters settings to be added.

### stats
Get some basic stats on a current subscription. Use -t [title] for matching against the subscription title, -u [url] for matching against the url (e.g. check all subs from the BBC). It no matching is done, it will loop through all current subs. Allows you to see 
* publishing frequency over the past five weeks (how many episodes and on what weekdays they publish)
* latest episode title and date
* average size (Mb) and length (hours:minutes) of an episode

`stats` is automatically called when using `add` after entering a url.

### search
Search for shows to add to your subscription list. Uses the [Audiosear.ch](https://audiosear.ch) API. Match against  title (-t), keyword (-k) (searches title AND description) and/or network (-n). 'Networks' are a restricted list of publishers. You can see the full list by running `poca-subscribe --list-networks` but major corporations, like NPR and the BBC, are just what you would expect. Works best as a restriction on title/keyword search (e.g. `-t life -n npr`)

In order to make use of it you have to:
* install audiosearch (`pip3 install audiosearch`) It is not automatically installed with poca as it is not a requirement for the core program. 
* register your own application and get an oauth `id` and `secret` to add to your `poca.xml`. You can do that @ [https://www.audiosear.ch/oauth/applications](https://www.audiosear.ch/oauth/applications)

Once you have found and selected what you were looking for, you can add the show to your subscriptions similar to manually adding it (except we know the url).

### delete
Delete a subscription. Goes through all subscriptions and asks you to decide on delete/keep. List can be narrowed using the command-specific `-t/--title TITLE` or `-u/--url URL` parameters.

### toggle 
Toggle the state attribute of a subscription between active and inactive. Goes through all subscriptions and asks you to decide on setting as active or inactive. Inactive subscriptions are not updated. Subscriptions with no state attribute are considered active. List can be narrowed using the command-specific `-t/--title TITLE` or `-u/--url URL` parameters.

### list
Prints out a list of subscriptions. List is sorted by category attribute is any are present.