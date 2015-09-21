# Configuration - the poca.xml file

The poca.xml file contains all poca's general and subscription specific configuration. During setup a template configuration file will be placed in the /etc directory. To get started simply run 'poca' once to get a copy of this file placed in ~/.poca. The file contains three random podcast selections simply to illustrate the workings of the configuration.

XML has been chosen for configuration for [these reasons](http://stackoverflow.com/a/791781) as well as being an obvious choice given that podcast RSS feeds are XML as well. 

The configuration file must validate as correct XML. If you get errors related to the configuration file, please use an online xml validation service (google 'xml validation' to find any number of such services) to check if your file validates before submitting error reports. In XML configuration there is no need for single or double quotes or escaping characters. URLs are entered as they would in a browser, paths are entered as they would on the command line, except without quotes or escaping e.g. spaces and the like.

The configuration file is created to be as self-explanatory as possible. It is divided into two main parts, settings and subscriptions. Settings contains general settings, while subscriptions contains, well, a list of all the podcasts you want to subscribe to.

## Settings
Settings allows you to configure three aspects of how poca works:
* base_directory: The directory that will contain the audio files. Under this directory poca will create a subdirectory for each subscription:
`    base_directory`
`        |--- subscription directory`
`        |        |--- something.mp3`
`        |        |--- somethingother.mp3`
`        |        |--- ...`
`        |--- subscription directory`
`        |         |--- ...`
`    etc.`

