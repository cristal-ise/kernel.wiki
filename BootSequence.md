Starting from StandardServer.start, as called by the Tanuki Java Service Wrapper.

1. `StandardServer.standardInitialisation(args)` - brings up a CRISTAL kernel server
  1. `AbstractMain.readC2KArgs(args)` - parses [[Command-line Arguments]]. 
    * Converts all **command-line args** into name/value pairs in a Properties object
    * Opens default **log stream**. Default is System.out at log level 0, overridden by -logLevel and -logFile args.
    * **Config file** given by -config loaded into Properties object. BadArgumentsException thrown if arg not given.
    * **Connect file** given by -connect merged over properties. BadArgumentsException thrown if arg not given.
    * **'LocalCentre'** property set to clc file name if not already in properties.
    * **Argument Properties merged** over properties.
  1. `Gateway.init(Properties, ResourceLoader)`
    * **[[CRISTAL Properties]]** created, supplied properties added
    * If custom **[[ResourceLoader]]** not supplied, default one is created. In the default ResourceLoader, the kernel resource location is set to `com/c2kernel/utils/resources/`
    * **Kernel [[CastorXMLUtility]]** is created, and parses all mapfiles listed in kernel resource `mapFiles/index`. This creates a Castor XMLContext of validated map files for marshalling and unmarshalling of kernel objects.
    * **[[ModuleManager]]** is created, with all module definition file URLs given by the ResourceLoader (in the default ResourceLoader, this is found by `ClassLoader.getSystemResources("META-INF/cristal/module.xml")`)
      * A special [[XMLSchema]] object is created directly from the kernel Module schema located in `boot/OD/Module.xsd`. This will be imported later as an Item.
      * Each **Module Definition File is loaded** using the ResourceLoader, and validated against the schema. The module dependencies are verified, and the modules are ordered so they each follow their dependencies. Any properties defined by the `<Config>` element are collected, filtered according to whether the current process is a client or a server.
    * The **module properties** are merged into the Kernel Properties, in their dependency order.
    * The **Kernel Properties** are again merged with the properties supplied in the method **arguments**, so they take precedence over any module properties.
    * Any **translation file** is loaded, using the `language.file` property.
    * Any client startup scripts are run, if this is a client process.
  1. `Gateway.connect()` - makes a root connection to the **LDAP** directory
    * **LDAP properties** are loaded from the Kernel Properties. Host, port, user and password must be set.
    * **[[LDAPLookup]]** is created
      * EntityPath and DomainPath **root contexts** are derived from the global, root and local paths defined in the kernel properties.
      * The **[[NextKeyManager]]**, **[[LDAPPropertyManager]]** and **[[LDAPRoleManager]]** objects are initialized
    * `Gateway.setup()` - initializes the [[ClusterStorage]] and [[Proxies|proxy]] systems
      * `TransactionManager()` -  creates the **[[TransactionManager]]**, which manages locks, and fairly atomic transactions on top of the storages
        * `ClusterStorageManager()` - creates the **[[ClusterStorageManager]]**, which loads and manages the individual Cluster Storage implementations
      * `EntityProxyManager()` - initialises the **[[EntityProxyManager|proxy client]]**, though it has nothing to connect to yet
  1. `Logger.initConsole("ItemServer")` - creates the **server console** listener for remote administration. See [[Logger]]
  1. `Gateway.startServer` - starts the **server components** of the process
    * `LDAPLookup.install` - checks that the **LDAP directory tree** exists with its basic set of entries as defined in `boot/LDAPboot.txt` (entity, entity/last, domain, and domain/agent). entity/last is the entity key sequence tracker, and is set to 0 if it didn't already exist.
    * `EntityProxyManager.initServer()` - creates the **server proxy listener** for clients to receive data change notification, on the port given by the property `ItemServer.Proxy.port`, and on the interface specified by `ItemServer.name`
    * The **ORB** is initialized.
    * The **[[CorbaServer]]** is initialized, which sets up and activates the **POA**
    * `Bootstrap.run()` - kernel description bootstrapping
      * The **core administrative agents** are checked and created if missing
      * The server Item is created, and the proxy client is reinitialized to connect to it.
      * The [[Bootstrap]] thread is started

At this point all server components are up, and it is considered functional. The Bootstrap process will proceed, verifying all boot and module descriptions against the versions bundled in the kernel and module jars, and creating Module Items for each installed module.