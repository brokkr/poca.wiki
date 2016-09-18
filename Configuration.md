# Configuration - the poca.xml file

The poca.xml file contains all poca's general and subscription specific configuration. During setup a template configuration file will be placed in the /etc directory. To get started simply run 'poca' once to get a copy of this file placed in ~/.poca. The file contains some podcast selections for illustration purposes.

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
Poca allows for modifying the id3 headers of the downloaded files by setting override values on a subscription basis. Within the 'settings' context two metadata options allow you to choose what format poca should use when writing id3 headers.  Only saving as id3 v2.4 is supported from poca 0.5 and onwards.

* **id3encoding** determines the encoding for the id3 header. It has the valid values **latin1** and **utf8**.
* **id3removev1** allows you to remove id3v1 headers (if any exist) from the files. It has the valid values **yes** and **no**.

## Subscriptions
Each **subscription** is created as an element under the **subscriptions** element. The structure of a subscription element is as follows:
```
<subscription>
    <title>...</title>
    <url>...</url>
    <max_number>...</max_number>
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
* **title**: Title of show/subscription. Used only to name the subscription subdirectory under the **base_dir**, not to insert into ID3 headers. _Required_ 

* **url**: The address of the RSS feed of the podcast. _Required_

* **max_number**: The maximum number of episodes (integer) for the subscription to have at any one time. Only the [max_number] most recent episodes will be downloaded. If this is not set poca will - unless otherwise restricted - download all files in the feed. _Optional_ 

* **metadata**: Each element under **metadata** is a field in the id3 header that should be overwritten or added (if there is no such field in the original id3 header). _Optional_
   * Example: The 'Savage Love' podcast has the publisher 'The Stranger' as the value of the 'artist' field. I prefer to have the name of the host as the 'artist'. This can be done by creating an `<artist>Dan Savage</artist>` element.
   * Example: If your player arranges files by genre, it might be advantageous to have all podcasts genre labelled 'podcasts' in a uniform fashion by inserting a `<genre>podcast</genre>` element. 
A list of all the field names that poca recognises can be found on the [ID3 frames](https://github.com/brokkr/poca/wiki/ID3-frames) page. <br></br>If you do not wish to overwrite any metadata simply leave out the **metadata** element of your subscription and poca will not touch the id3 headers in the files of that subscription. This applies as well if the files do not use id3 headers (e.g. Ogg files).