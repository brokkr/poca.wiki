## Idea: Reorganise output
* Output content resides in output module. Only success/failure, file names, titles, sizes, etc. and error messages are passed to it.
* Text variables are defined in an easy to read unified way and organised logically
* One output function/class for each situation (maybe with some inheritance?)
* We pass the outcome of the operation from service module to main loop to output module.
* Outcome always includes either custom msg (when we have better ones than exception) or str(exception). Success outcome may or may not require msg (name of file or title of sub?)
* Main program doesn't care about success or failure when logging. It logs events (e.g. file removal) and leaves it to output to decide on success output/failure output, news reporting etc.
* The output module reads succes or failure of operation from outcome instance
* The output module then decides what logger/handler gets what.
* E.g. Feed is parsed successfully. We pass the outcome to output. Unless we're debugging only NullHandler gets word. If feed is parsed unsuccessfully, we still pass outcome to output in same way. But output decides to inform streamHandler due to outcome.success = False. 
* Division of labour: Main program decides on what to do (e.g. downloads, quitting, skipping etc.), output decides on output.

## CLI Options
* There should be three output levels that apply equally to stream and file:
   * DEBUG mode: All events
   * INFO mode: Changes
   * ERROR mode: Only error events
* There should be a single parameter (-q/--quiet( that turns on and off the streamhandler regardless of output level. Thus DEBUG + quiet is an option but It will not produce any output at all unless file logging is enabled.

## Logging module
* Rather than attaching logger to custom output instance could we do it the other way round?
* If we attach custom output to logger instance will the custom output object be accessible in the same way that the logger methods are?
* It's probably not partiularly kosher but subclassing logging seems to require quite a lot of effort. This would seem to be a shortcut.

## Categorising output events and output types 
#### Error events
* Showstoppers: Causes main program to quit
* Subscription skippers: Causes main program to 'continue' with next subscription, abandoning current
* Entry skippers: Causes main program to continue with next entry, abandoning current
