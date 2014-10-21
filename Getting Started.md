Getting Started
===============

Dependencies
------------

CRISTAL is a Java-based application server, which requires a directory server. Optionally, it can store its data in a database. The kernel library itself provides only the description-driven CRISTAL runtime with a very basic set of descriptions, and to obtain a usable server and client additional components will be needed. The project:cristal-dev has been created to provide a CRISTAL application that can introduce users to the creation and management of descriptions, on top of an OpenLDAP directory (provided by project:cristal-ldap) and the eXist Native XML Database (using project:cristal-xmldb).

### Java 

* CRISTAL required Java 1.6 or higher. It works with both the standard Oracle JDK and OpenJDK.
* Server JRE on Windows:
http://www.oracle.com/technetwork/java/javase/downloads/server-jre7-downloads-1931105.html
Set JAVA_HOME, add java/bin dir to PATH, associate .jar with bin/java.exe -jar

* Latest OpenJDK on Linux

### eXist

* Download from: http://sourceforge.net/projects/exist/files/latest/download and install.
* Install it as a service/daemon
* Default username and password is admin/admin. Change this if you need it to be secure, but make a note of your settings.

### OpenLDAP

On Windows, install "Cygwin":http://cygwin.com including the openldap-server and cygrunsrv components.

* Copy cristal-ldap:source:/openldap/cristal.schema into /etc/openldap/schema/
* Add reference to schema in slapd.conf:`include /etc/openldap/schema/cristal.schema`
* Set suffix, rootdn, rootpw
* Install as service/daemon. On windows use "cygrunsrv":http://www.rigsb.net/2009/04/16/run-openldap-as-a-windows-service-via-cygwin

On Linux, openldap-server should be available in your distribution's repositories.

On Ubuntu e.g. 12.04 release, use the following instructions
* Copy cristal-ldap:source:/openldap/cristal.schema into /etc/ldap/schema/
* Add reference to schema in /etc/ldap/slapd.conf: `include /etc/ldap/schema/cristal.schema`
* Set suffix, rootdn, rootpw


Running dev server and gui
---------------------------

To Be Done

