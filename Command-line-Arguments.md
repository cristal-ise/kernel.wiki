These are the parameters supported by the com.c2kernel.process.AbstractMain.readC2KArgs():

* *-logLevel [0-19]*: Sets the log level of the system console
* *-logFile <path>*: Redirects the system console to a file
* *-config <file>*: File to read process-specific [[CRISTAL Properties]] from.
* *-connect <file>*: File to read centre-specific [[CRISTAL Properties]] from that will override the -config properties.
* *-resetIOR*: Use this to launch the server in [[Reset IORs]] mode

As of 3.0, all command-line parameters are added to the [[CRISTAL Properties]], so may be used to override config file settings.