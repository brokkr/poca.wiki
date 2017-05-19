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

### delete
Delete a subscription. Goes through all subscriptions and asks you to decide on delete/keep. List can be narrowed using the command-specific `-t/--title TITLE` or `-u/--url URL` parameters.

### toggle 
Toggle the state attribute of a subscription between active and inactive. Goes through all subscriptions and asks you to decide on setting as active or inactive. Inactive subscriptions are not updated. Subscriptions with no state attribute are considered active. List can be narrowed using the command-specific `-t/--title TITLE` or `-u/--url URL` parameters.

### list
Prints out a list of subscriptions. List is sorted by categroy attribute is any are present.