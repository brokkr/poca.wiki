## Structure
The `<settings>` element contains the following options:

### base_dir
The directory that will contain the audio files. Under this directory poca will create a subdirectory for each subscription:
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

### useragent
This is a fallback option. Some webmasters block download requests from certain user agents in an attempt to prevent ['scraping'](https://en.wikipedia.org/wiki/Web_scraping). This is a rather futile endeavour in any situation as it is easy if cumbersome to spoof another user agent, e.g. a browser, and a downright pointless one in a podcast situation. It's mostly unnecessary but some smaller sites may require such techniques. Poca will always first attempt download with the 'honest' user agent declaration (Python's urllib). This option allows poca to make a second attempt in case of failure due to blocking, only this time with a spoofed user agent. Enter any user agent string you want - you can find some useful ones in [this big list](https://techblog.willshouse.com/2012/01/03/most-common-user-agents/) - or leave it empty/remove it if you don't want poca to use spoofing at all. We suggest you leave as it is and only return to it if you see lots of messages like this when you run poca: "Download failed. HTTP Error 403: Forbidden".

Poca allows for modifying the id3 headers of the downloaded files by setting override values on a subscription basis. Within the 'settings' context two metadata options allow you to choose what format poca should use when writing id3 headers.  Only saving as id3 v2.4 is supported from poca 0.5 and onwards.

### id3encoding
This determines the encoding for the id3 header. It has the valid values **latin1** and **utf8**. It will only be applied in any given subscription if the subscription settings include id3 overrides.

### id3removev1
This allows you to remove id3v1 headers (if any exist) from the files. It has the valid values **yes** and **no**. It will only be applied in any given subscription if the subscription settings include id3 overrides.
