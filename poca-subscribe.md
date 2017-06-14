## Help
```
usage: poca-subscribe [-h] [-c CONFIG]
                      {add,list,tags,delete,toggle,stats,search} ...

poca-subscribe 0.9 : A subscription management tool for poca

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Use alternate config directory

commands:
  'poca-subscribe command --help' for futher information

  {add,list,tags,delete,toggle,stats,search}
    add                 Add a new subscription interactively
    list                List current subscriptions
    tags                List available id3 tags
    delete              Remove subscription, delete files
    toggle              Set state of current subscriptions
    stats               Get feed stats for current subscriptions
    search              Search for show on audiosear.ch
```
Each command also has it's own set of flags/arguments. Run ```poca-subscribe [command] --help``` to see them. 

## Commands

### add
Add a subscription. `add` starts up a step-by-step setup assistant that allows you to enter a title, url, max_number setting etc. Once completed, the resulting subscription is added to your poca.xml. Does not at the moment allow for metadata and filters settings to be added.

### search
Search for shows to add to your subscription list. Uses the [Audiosear.ch](https://audiosear.ch) API. Match against  title (-t title) or keyword (-k keyword) (searches title AND description) and/or network (-n network). 'Networks' are an Audiosear.ch curated list of publishers. You can see the full list by running `poca-subscribe --list-networks` but major corporations, like NPR and the BBC, are just what you would expect. Works best as a restriction on title/keyword search (e.g. `-t life -n npr`)

In order to make use of it you have to:
* install audiosearch (`sudo pip3 install audiosearch`) It is not automatically installed with poca as it is not a requirement for the core program. 
* register your own application and get an oauth `id` and `secret` to add to your `poca.xml`. You can do that @ [https://www.audiosear.ch/oauth/applications](https://www.audiosear.ch/oauth/applications)

Once you have found and selected what you were looking for, you can add the show to your subscriptions similar to manually adding it (except we know the url).

### stats
Get some basic stats on a current subscription. Use -t [title] for matching against the subscription title, -u [url] for matching against the url (e.g. check all subs from the BBC). If no matching is done it will loop through all current subs. Prints:
* publishing frequency over the past five weeks (how many episodes and on what weekdays they publish)
* latest episode title and date
* average size (Mb) and length (hours:minutes) of an episode

`stats` is automatically called when using `add` after entering a url or selecting a show in `search`.

Example:
```
PYTHON BYTES
Author: Michael Kennedy                                     PUBLISHED / 5 WEEKS
Title:  Python Bytes

Last episode: #29 Responsive Bar Charts with Bokeh, Flask,
Published:    08 Jun 2017                                               ▮
                                                                     ▮ ▮
Avg. size of episode:   15 Mb                                        ▮ ▮
Avg. length of episode: 20m                                 M  T  W  T  F  S  S

```

### delete
Delete a subscription. Goes through all subscriptions and asks you to decide on delete/keep. List can be narrowed using the command-specific `-t/--title TITLE` or `-u/--url URL` parameters.

### toggle 
Toggle the [state](https://github.com/brokkr/poca/wiki/Subscriptions#state) attribute of a subscription between active and inactive. Goes through all subscriptions and asks you to decide on setting as active or inactive. Inactive subscriptions are not updated. Subscriptions with no state attribute are considered active. List can be narrowed using the command-specific `-t/--title TITLE` or `-u/--url URL` parameters.

### list
Prints out a list of subscriptions. List is sorted by category attribute if any are present.

### tags
Prints out all useable id3 tags (use grep/less). Poca uses Mutagen's [EasyID3](http://mutagen.readthedocs.io/en/latest/user/id3.html#easy-id3) editor so it understands sensible tag names, i.e. 

Don't:
```
<metadata>
    <TALB>Call of the Wild<TALB>
</metadata>
```
Do:
```
<metadata>
    <album>Call of the Wild<album>
</metadata>
```
Ogg, FLAC et al. use VorbisComment with no restrictions on tag names (though there are [conventions]((https://xiph.org/vorbis/doc/v-comment.html))).