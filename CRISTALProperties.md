Listed below are the currently supported CRISTAL properties. 

If AbstractMain.readC2KArgs() is used, for example when running a process that uses either org.cristalise.kernel.process.StandardServer, Properties are collected from various places in a specific order:

1. Command-line parameters
2. Module &lt;Config&gt; elements
3. Server/client specific config file given with the -config parameter
4. Centre-specific config file (.clc) given by the -connect  parameter
5. Command-line parameters

Later properties overwrite ones defined earlier, which is why the command-line parameters appear twice.

### Centre-specific

These properties configure a server or client with particular parameters for a centre e.g. connection settings. They are usually collected in a 'clc' file which defined the centre.


| Property | Description | Example value |
|----------|-------------|---------------|
| Authenticator | Object or classname of the authentication manager that will be used by Gateway.connect to authenticate the user and pass their credentials to other Gateway components | LDAPAuthManager or instance |
| Lookup | Object or classname of the naming and directory manager to use | LDAPLookup or instance |
| ItemServer.name | Hostname of machine on which the Cristal Java VM runs | cristal2.cern.ch |
| ItemServer.Proxy.port | The port on which the change notification server is listening | 1553 |
| ItemServer.Console.port | The port on which the debugging server is listening. | 88 |
| ItemServer.HTTP.port | The port of the experimental HTTP item server | 8000 | 
| ItemServer.iiop | Port for the CORBA ORB | 1500 | 
| LDAP.host <br> LDAP.port | The hostname and port of the server running the OpenLDAP instance | cristal2.cern.ch <br> 389 |
| LDAP.user <br> LDAP.password | Connection parameters for the server to log in as the root user |	cn=Manager,o=cern,c=ch <br> password |
| LDAP.GlobalPath | The DN of the top level node on the LDAP server | o=cern,c=ch | 
| LDAP.RootPath | The LDAP DN of the root for all Cristal centres | cn=Cristal | 
| LDAP.LocalPath | The root DN of this particular Local Centre | cn=dev | 
| LDAP.useOldProps | Used to connect to servers running Cristal 2.1 or below, which use a different LDAP property structure. | false | 

### Process-specific

These properties configure server or client processes. Some are included in module definitions.

| Property | Server/Client | Description | Example value |
|----------|---------------|-------------|---------------|
| ClusterStorage | Both | Ordered list of implementation of the ClusterStorage interface that Cristal will use for storage of item local objects. Precedence is left to right. If package name is not supplied, com.c2kernel.persistency is implied | LDAPClusterStorage, XMLClusterStorage |
| NextKeyManager | Server | Object or classname of the system key sequence manager | LDAPNextKeyManager or instance |
| LocalCentre (not used in 3.0) | Both | The centre to connect to/start as. Avoids having to specify the clc file in the arguments. | MyCentre | 
| XMLStorage.root | Server | Root directory of XML file storage | /var/lib/cristal/db | 
| AdminPassword | Server | Password for the built-in ‘admin’ and ‘system’ users | admin12345 | 
| ItemServer.Console.allow
| ItemServer.Console.deny | Server | Host allowed to connect to the debug console, or those not. Only one value should be present. Allow overrides deny. | localhost,cristal-dev |

