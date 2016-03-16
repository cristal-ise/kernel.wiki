**WARNING: This page has been copied raw from the CRISTAL 2.x wiki for the purposes of preservation, so may be out-of-date, links may be broken, and the formatting is probably rubbish.**

These are the parameters supported by the com.c2kernel.process.AbstractMain.readC2KArgs():

* *-logLevel [0-19]*: Sets the log level of the system console
* *-logFile <path>*: Redirects the system console to a file
* *-config <file>*: File to read process-specific [[CRISTAL Properties]] from.
* *-connect <file>*: File to read centre-specific [[CRISTAL Properties]] from that will override the -config properties.

As of 3.0, all command-line parameters are added to the [[CRISTAL Properties]], so may be used to override config file settings.