# Installation
Download the unique `json_generator.spl` package file from github.

On the Search Head, as an admin :
* From the GUI:
> Apps, Manage Apps, Install App from file

> Select `json_generator.spl` from your local file system

> Clic `Open`

> Clic `Upload`

* From CLI:
> Open a terminal session to your Search Head

> Upload `json_generator.spl` from any FTP or SCP service you are used to

> from a Linux OS, run the command : `$SPLUNK_HOME/splunk/bin/splunk add package json_generator.spl`

> from a Windows OS, run the command : `$SPLUNK_HOME\splunk\bin\splunk add package json_generator.spl`

Then restart the Search Head

## Upgrade
Follow the Installation procedure with a newer version of the application.

From the GUI, check the box `Upgrade App` before selecting `Upload`

## Uninstallation
* From CLI:
> run the command : splunk remove app json_generator

> restart the Search Head