# Configuration - the poca.xml file

The `poca.xml` file contains all poca's general and subscription specific configuration. To get started simply run `poca` once to get a basic config file placed in `~/.poca`. The file contains a few preselected podcast selections only for illustration purposes.

The configuration file _must validate as correct XML_. If you get errors related to the configuration file, please use an online xml validation service (google 'xml validation' to find any number of such services) to check if your file validates before submitting error reports. There is no need for quotes or escaping characters, simply enter values between tags. This goes for titles, paths, regexes and urls.

The configuration file is created to be as self-explanatory as possible. It is divided into two main parts, settings and subscriptions. Settings contains general settings, while subscriptions contains a list of all the podcasts you want to subscribe to.

## Settings
* **base_dir**: The directory that will contain the audio files. Under this directory poca will create a subdirectory for each subscription:
```
    base_dir
        |--- my_podcast
        |        |--- ep01.mp3
        |        |--- ep02.mp3
        |        |--- ...
        |--- my_other_podcast
        |         |--- ...
    etc.
```
* **useragent** is a fallback option. Some webmasters block download requests from certain user agents in an attempt to prevent ['scraping'](https://en.wikipedia.org/wiki/Web_scraping). This is a rather futile endeavour in any situation as it is easy if cumbersome to spoof another user agent, e.g. a browser, and a downright pointless one in a podcast situation. It's mostly unnecessary but some smaller sites may require such techniques. Poca will always first attempt download with the 'honest' user agent declaration (Python's urllib). This option allows poca to make a second attempt in case of failure due to blocking, only this time with a spoofed user agent. Enter any user agent string you want - you can find some useful ones in [this big list](https://techblog.willshouse.com/2012/01/03/most-common-user-agents/) - or leave it empty/remove it if you don't want poca to use spoofing at all. We suggest you leave as it is and only return to it if you see lots of messages like this when you run poca: "Download failed. HTTP Error 403: Forbidden".

Poca allows for modifying the id3 headers of the downloaded files by setting override values on a subscription basis. Within the 'settings' context two metadata options allow you to choose what format poca should use when writing id3 headers.  Only saving as id3 v2.4 is supported from poca 0.5 and onwards.

* **id3encoding** determines the encoding for the id3 header. It has the valid values **latin1** and **utf8**. It will only be applied in any given subscription if the subscription settings include id3 overrides.
* **id3removev1** allows you to remove id3v1 headers (if any exist) from the files. It has the valid values **yes** and **no**. It will only be applied in any given subscription if the subscription settings include id3 overrides.

## Subscriptions
Each **subscription** is created as an element under the **subscriptions** element. The structure of a subscription element is as follows:
```
<subscription>
    <title>...</title>
    <url>...</url>
    <max_number>...</max_number>
    <from_the_top>...</from_the_top>
    <metadata>
        <headerfield1>...</headerfield1>
        <headerfield2>...</headerfield2>
        <headerfield3>...</headerfield3>
    </metadata>
    <filters>
        <filename>...</filename>
        <title>...</title>
        <weekday>...</weekday>
        <hour>...</hour>
        <after_date>...</after_date>
    </filters>
</subscription>
```
And here is an example of a subscription to a news in French podcast:
```
<subscription>
    <title>francais facile</title>
    <url>http://www.rfi.fr/radiofr/podcast/journalFrancaisFacile.xml</url>
    <max_number>3</max_number>
    <metadata>
        <artist>Radio France Internationale</artist>
        <album>Journal en français facile</album>
        <genre>podcast</genre>
    </metadata>
</subscription>
```
### Required elements
* **title**: Title of show/subscription. Used only to name the subscription subdirectory under the **base_dir**, not to insert into ID3 headers. 

* **url**: The address of the RSS feed of the podcast. 

### Optional elements
* **max_number**: The maximum number of episodes (integer) for the subscription to have at any one time. Only the [max_number] most recent episodes will be downloaded. If this is not set poca will - unless otherwise restricted - download all files in the feed. This setting replaces the `max_mb` setting in versions of poca prior to 0.6.

* **from_the_top** is an alternative to default mode. The latter prioritises later episodes over newer: If `max_number` is 4, poca will download the latest 4 episodes. If from_the_top is set to 'yes', poca will instead start at the beginning, downloading the oldest 4 episodes. To move forward in the feed, you simply delete old files (episodes 1 and 2). Poca will detect this and fill up the `max_number` quota with newer files (episodes 5 and 6). This is useful for audiobook-style podcasts like _Serial_ or working your way through old episodes of a newly discovered podcast. 

* **metadata**: Each element under **metadata** is a field in the id3 header that should be overwritten or added (if there is no such field in the original id3 header). If you do not wish to touch the id3 headers simply leave out the **metadata** element altogether. 
   * Example: The 'Savage Love' podcast has the publisher 'The Stranger' as the value of the 'artist' field. I prefer to have the name of the host as the 'artist'. This can be done by creating an `<artist>Dan Savage</artist>` element.
   * Example: If your player arranges files by genre, it might be advantageous to have all podcasts genre labelled 'podcasts' in a uniform fashion by inserting a `<genre>podcast</genre>` element. 
A list of all the field names that poca recognises can be found on the [ID3 frames](https://github.com/brokkr/poca/wiki/ID3-frames) page.
* **filters** contains one or more of the following tags that filter the entries in the feed based on various criteria. All filters are positive in the sense that the entry must meet the criterion to be INCLUDED. Each filter can only be used once per subscription.
   * **filename**: The filename of the entry must match this string in order to be included. Note that the value is interpreted as a regex, so certain characters should be escaped (e.g. a literal point should be written '\.') Apart from this it is perfectly possible to use simple strings and ignore the regex aspect.
      * Example: `<filename>\.mp3$</filename>` excludes the videos from Ricky Gervais' podcast.
   * **title**: The same as above, only for the title in the RSS feed (not in the music file's metadata)
      * Example: `<title>Wires</title>` only gets the 'Within the Wires' episodes from the Welcome to Nightvale feed.
   * **hour**: The hour (24h-format) at which the entry was published. This is useful for podcasts that put out more episodes a day than you need, e.g. news broadcasts. 
      * Example: `<hour>21</hour>` only gives you the evening edition of BBC's Newshour.
   * **weekday**: Excludes all episodes not published on the specified weekdays. Each weekday to be included is written as a single digit where Monday is 0, Tuesday is 1, etc, up to 6 for Sunday. 
      * Example: `<weekday>024</weekday>` to get Monday, Wednesday, and Friday episodes.
   * **after_date**: Only includes episodes published on or at a later time than the specified date. Format is YYYY-MM-DD. This is useful is you don't want to restrict the `max_number` of the subscription but still avoid downloading the entire back catalogue.
      * Example: `<after_date>2016-08-23</after_date>` will ignore all episodes published before August 23rd 2016.
