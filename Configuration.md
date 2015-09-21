# Configuration - the poca.xml file

The poca.xml file contains all poca's general and subscription specific configuration. During setup a template configuration file will be placed in the /etc directory. To get started simply run 'poca' once to get a copy of this file placed in ~/.poca. The file contains three random podcast selections simply to illustrate the workings of the configuration.

XML has been chosen for configuration for [these reasons](http://stackoverflow.com/a/791781) as well as being an obvious choice given that podcast RSS feeds are XML as well. 

The configuration file must validate as correct XML. If you get errors related to the configuration file, please use an online xml validation service (google 'xml validation' to find any number of such services) to check if your file validates before submitting error reports. In XML configuration there is no need for single or double quotes or escaping characters. URLs are entered as they would in a browser, paths are entered as they would on the command line, except without quotes or escaping e.g. spaces and the like.

The configuration file is created to be as self-explanatory as possible. It is divided into two main parts, settings and subscriptions. Settings contains general settings, while subscriptions contains, well, a list of all the podcasts you want to subscribe to.

## Settings
Settings allows you to configure three aspects of how poca works:
* **base_directory**: The directory that will contain the audio files. Under this directory poca will create a subdirectory for each subscription:
```
    base_directory
        |--- subscription directory
        |        |--- something.mp3
        |        |--- somethingother.mp3
        |        |--- ...
        |--- subscription directory
        |         |--- ...
    etc.
```
* **metadata**: Metadata refers to the id3 headers of (mostly) mp3 files taht contain information about such things as title, artist, album, genre etc. Poca allows for modifying the id3 header of the downloaded file by setting override values on a subscription basis. Within the 'settings' context metadata allows you to choose what format poca should use when writing id3 headers. Sepcifically it allows you to choose 
    * What version of ID3 (**id3version**) should be used: **2.3** or **2.4**
    * What encoding (**id3encoding**) should be used: **latin1**, **utf16**, **utf16be**, or **utf8** (only with version 2.4) 
    * If ID3v1 tags should be removed: **yes** or **no**
<br /><br />In short, the advantage of using version 2.4 is that it allows for using utf8 encoding. The disadvantage is that a lot of hardware (e.g. the Sandisk Sansa Clip models) and software (including all Windows operating systems) still does not recognise version 2.4, only 2.3. If all this means nothing to you and your podcasts are in English or another Western European language, you can safely leave the settings to their defaults. If not you might try changing **id3version** to 2.4 and encoding to **utf8** and test it with your mp3 player.

* **mail_account**: _Currently not in use_. Intended to setup a mail configuration so that poca can inform of any errors encountered by email. Useful if the program is running as a cron job and so problems would only be noticed when podcasts failed to update.

## Subscriptions
Each **subscription** is created as an element under the **subscriptions** element. The structure of a subscription element is as follows:
```
<subscription>
    <title>...</title>
    <url>...</url>
    <max_mb>...</max_mb>
    <metadata>
        <headerfield1>...</headerfield1>
        <headerfield2>...</headerfield2>
        <headerfield3>...</headerfield3>
    </metadata>
</subscription>
```
And here is an example of a subscription to a news in French podcast:
```
<subscription>
    <title>francais facile</title>
    <url>http://www.rfi.fr/radiofr/podcast/journalFrancaisFacile.xml</url>
    <max_mb>20</max_mb>
    <metadata>
        <artist>Radio France Internationale</artist>
        <album>Journal en français facile</album>
        <genre>podcast</genre>
    </metadata>
</subscription>
```
* **title**: Title of show/subscription. Used only to name the subscription subdirectory under the **base_directory**, not to insert into ID3 headers. _Required_ 

* **url**: The address of the RSS feed of the podcast. _Required_

* **max_mb**: The maximum number of megabytes (integer) to be allotted to the subscription. Only the most recent episodes will be downloaded and of those only those that can be fitted within the allotted space. E.g. if each episode takes up 7 Mb, a **max_mb** setting of 20 will cause the latest two episodes to be downloaded. _Required_ 

* **metadata**: Each element under **metadata** is a field in the id3 header that should be overwritten or added (if there is no such field in the original id3 header). Example: The 'Savage Love' podcast has 'The Stranger' as the value of the 'artist' field in the id3 header. 'The Stranger' is the publisher of the podcast but I prefer to have the name of the host - Dan Savage - as the 'artist'. This can be done by creating an 'artist' element for the subscription and giving it the value 'Dan Savage'. Or if your player arranges files by genre, it might be advantageous to have all podcasts genre labelled 'podcasts' in a uniform fashion. A list of all the field names that poca recognises can be found on the [ID3 frames](https://github.com/brokkr/poca/wiki/ID3-frames) page. <br /><br />
If you do not wish to overwrite any metadata simply leave out the **metadata** element of your subscription and poca will not touch the id3 headers in the files of that subscription. This applies as well if the files do not use id3 headers (e.g. Ogg files)