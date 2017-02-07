## Email settings
The following settings are required for using email logging
* **only_errors**: If set to True/yes, only errors will be logged to email. This does not affect file logging. If set to False/no all the notifications you find in the file log will go into the log emails as well (episodes downloaded, removed, user deleted etc.). Default is False.
* **threshold**: The number of entries required before an email is sent. Poca will send at most one email per run. At the end of the run the number of logged entries is compared to threshold value and if it is equal to or greater than that number, the logged entries are emailed off and the cache is cleared. Otherwise the entries are saved to the cache and included next time Poca runs. So a value of 1 means that a run that produces any entries (or errors if only_errors is set) will fire off an email. A run that produces 56 entries will likewise fire off a single email. A run that produces no entries will not result in an email. Increasing this setting is mostly useful in combination with **only_errors**. By setting a threshold of say 10, 20 or 30, you will get notified when a subscription consistently produces errors but not (instantly) when a server is merely offline for an hour or a single request gets lost. Default is 1.
* **fromaddr**: The sender address for the log emails
* **toaddr**: The recipient address for the log emails
* **host**: The email server's name/address. Defaults to 'localhost' if not set.
* **starttls**: To keep things simple Poca only accepts two kinds of setup: Either you relay without authentication on port 25 (probably only local servers) or you do submission with STARTTLS on port 587. Choose 'yes' for the latter, no for the former. Choosing 'yes' will require a `<password>` entry (see below), choosing 'no' will not. Defaults to 'no'.
* **password**: The password for the SMTP server. Only used with STARTTLS set to 'yes'.

If you intend to use a Gmail account, please be aware that you'll need to allow access for '[insecure apps](https://support.google.com/accounts/answer/6010255)' in order for password authentication over STARTTLS to work. 

### Examples
```
    <email>
         <fromaddr>me@localhost</fromaddr>
        <toaddr>me@localhost</toaddr>
    </email>
```
The very minimal configuration sends off one email for each run that produces any output. It relies on a local smtp server that accepts emails originating from the machine itself unquestioningly.



