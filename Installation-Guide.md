# Installing OpenDJ Servers
This chapter covers installation of OpenDJ server software and includes the following procedures:

* "To Prepare For Installation"

* "To Install OpenDJ Directory Server With the GUI"

* "To Start OpenDJ Control Panel"

* "To Separate OpenDJ Directory Server Tools From Data"

* "To Install OpenDJ Directory Server From the Command-Line"

* "To Install From the Debian Package"

* "To Install From the RPM Package"

* "To Install OpenDJ Directory Server With a Properties File"

* "To Move Data from a PDB Backend to a JE Backend"

* "To Install OpenDJ REST to LDAP Gateway"

* "To Install OpenDJ REST to LDAP Gateway (3.0)"

* "To Install OpenDJ DSML gateway"

## To Prepare For Installation
Make sure you have a required Java environment installed as described in [[Java Environment]].

If your default Java environment is not appropriate, set OPENDJ_JAVA_HOME to the path to the correct Java environment, or set OPENDJ_JAVA_BIN to the absolute path of the java command. The OPENDJ_JAVA_BIN environment variable is useful if you have both 32-bit and 64-bit versions of the Java environment installed, and want to make sure you use the 64-bit version.

Prevent antivirus and intrusion detection systems from interfering with OpenDJ directory server.

Antivirus and intrusion detection systems that do a deep inspection of database files are not compatible with OpenDJ directory server. Disable antivirus and intrusion detection systems, or at least prevent them from operating on OpenDJ directory server files.

Download community software releases through the Open Identity Community. Open Identity Community releases are thoroughly validated builds for Open Identity Community customers who run OpenDJ in production deployments, and for those who want to try or test with release builds.

The following OpenDJ X.Y.Z server software is available:
***
**opendj-X.Y.Z.zip, opendj-oem-X.Y.Z.zip (OEM Edition)**

Cross-platform OpenDJ directory server installation files.
***
**opendj_X.Y.Z-1_all.deb, opendj-oem_X.Y.Z-1_all.deb (OEM Edition)**

OpenDJ directory server native package for Debian and related Linux distributions.
***
**opendj-X.Y.Z-1.noarch.rpm, opendj-oem-X.Y.Z-1.noarch.rpm (OEM Edition)**

OpenDJ directory server native package for Red Hat and related Linux distributions.
***
**opendj-dsml-servlet-X.Y.Z.war**

Cross-platform OpenDJ DSML gateway web archive
***
**opendj-rest2ldap-servlet-X.Y.Z.war**

Cross-platform OpenDJ REST to LDAP gateway web archive
***
**Note**

>The OEM distribution of OpenDJ directory server does not include Berkeley DB Java Edition, and so does not support JE backends.

If you plan to install OpenDJ DSML gateway or OpenDJ REST to LDAP gateway, make sure you have an appropriate application server installed.

For a list of supported application servers, see [[Java Environment]].

If you plan to configure SSL or TLS to secure network communications between the server and client applications, get a properly signed digital certificate that your client applications recognize, such as one that fits with your organization's PKI or one provided by a recognized certificate authority.

To use the certificate during installation, the certificate must be located in a keystore provided with Java (JKS, JCEKS, PKCS#12), or on a PKCS#11 token. To import a signed certificate into a keystore, use the Java keytool command.

For details see [[Java Environment]].

## To Install OpenDJ Directory Server With the GUI
The OpenDJ setup command launches a wizard that lets you install OpenDJ directory server through a GUI.

**Note**
> If your environment picks up an old installation of Java, installation can fail. You might see an application error due to an old Java version.

After completing the steps in "To Prepare For Installation", follow these steps:

Unzip opendj-X.Y.Z.zip, and then run the setup command, described in [[setup]].

When you unzip opendj-X.Y.Z.zip, a top-level opendj directory is created in the directory where you unzipped the file. On Windows systems if you unzip opendj-X.Y.Z.zip, with Right-Click > Extract All, be sure to remove the trailing opendj-X.Y.Z directory from the folder you specify.

Find the **`setup`** command in the following locations:

* (UNIX|Linux) **`opendj/setup`**

* (Windows) **`opendj\setup.bat`**

Follow the instructions in the wizard.

The wizard presents the following screens:

* _Welcome_: summarizes the setup process and indicates the minimum required Java version.

* _License_: presents the license agreement to accept before installing OpenDJ software.

* _Server Settings_: prompts for basic server settings including installation path, host name, port numbers, secure connections, and credentials for the directory superuser (default bind DN: `cn=Directory Manager`).

* _Topology Options_: prompts for data replication options including whether this server is part of a replication topology, and if so, the port number and security settings for this server, as well as the connection settings for a remote replica, if available.

* _Directory Data_: allows you to import or to generate LDAP directory data as part of the setup process.

This screen also allows you to select the backend type for data storage.

* _Runtime Options_: allows you to adjust JVM settings as part of the setup process, for example, to allow OpenDJ to use more memory if necessary.

* _Review_: presents current selections so that you can check everything is correct before running setup, with the option to start OpenDJ directory server after setup completes.

* _Finished_: summarizes how setup completed, with the option to launch the OpenDJ control panel.

Figure A, "OpenDJ Control Panel" shows the top-level window with status information. OpenDJ control panel manages directory data, LDAP schema, indexes, monitoring, and JVM runtime options through a GUI.

_**Figure A OpenDJ Control Panel**_

![OpenAM Configuration Start](images/quickstart/openam-conf-start.png)

## To Start OpenDJ Control Panel
You might close OpenDJ control panel, or decide to start it later after closing the setup wizard:

* To launch OpenDJ control panel, run the **`control-panel`** command, described in [[control-panel]].

Depending on your host system, this command is one of the following:

* (Linux|UNIX) **`/path/to/opendj/bin/control-panel`**

* (Windows) **`C:\path\to\opendj\bat\control-panel.bat`**

## To Separate OpenDJ Directory Server Tools From Data
The OpenDJ directory server **`setup`** command starts with OpenDJ tools and libraries distributed with the software, and generates the configuration files, log files, and data files required to run the server and to hold directory data. By default, all the files are co-located. Optionally, you can choose to put the data files in a different location from the tools and server libraries. After OpenDJ server tools and libraries are installed, but before the **`setup`** command is run, an `instance.loc` file can be used to set a different location for the configuration, logs, and data files.

**Important**
>You cannot use a single set of server tools for multiple servers.

>Tools for starting and stopping the server process, for example, work with a single configured server. They do not have a mechanism to specify an alternate server location.

>If you want to set up another server after running the setup command, install another set of tools and libraries.

Follow these steps to put the configuration, logs, and data files in a different location:

* Before running the **`setup`** command, create an `instance.loc` file to identify the location.

The **`setup`** command tries to read `instance.loc` in the same directory as the **`setup`** command, such as `/path/to/opendj/`.

The `instance.loc` file contains a single line identifying either the absolute location, such as `/path/to/server`, or the location relative to the `instance.loc` file.

* Run the **`setup`** command to complete OpenDJ directory server installation.

The directories for the server configuration, logs, and data files are located in the directory identified in the `instance.loc` file.

## To Install OpenDJ Directory Server From the Docker container
see [Run OpenDJ from Docker](https://hub.docker.com/r/openidentityplatform/opendj/)

## To Install OpenDJ Directory Server From the Command-Line

## To Install From the Debian Package

## To Install From the RPM Package
**On Red Hat and related Linux distributions such as Fedora and CentOS, you can install OpenDJ directory server from the RPM package:**

Log in as superuser to install the software:
```bash
$ su
Password:
#
```

Before you install OpenDJ, install a Java runtime environment if none is installed yet.

You might need to download an RPM to install the Java runtime environment, and then install the RPM by using the rpm command:

```bash
# rpm -ivh jre-*.rpm
```
   
Install the OpenDJ directory server package:

```bash
# rpm -i opendj-3.5.3-1.noarch.rpm
Pre Install - initial install
Post Install - initial install

#
```
  
The RPM package installs OpenDJ directory server in the `/opt/opendj` directory, generates service management scripts, and adds man pages under `/opt/opendj/share/man`.

The files are owned by root by default, making it easier to have OpenDJ listen on ports 389 and 636.

Configure OpenDJ directory server by using the command **`/opt/opendj/setup`**:

```bash
# /opt/opendj/setup --cli
...
To see basic server configuration status and configuration you can launch
 /opt/opendj/bin/status
```
   
(Optional) Check OpenDJ directory server status:

```bash
# service opendj status
opendj status: > Running.
# /opt/opendj/bin/status


>>>> Specify OpenDJ LDAP connection parameters

Administrator user bind DN [cn=Directory Manager]:

Password for user 'cn=Directory Manager':

          --- Server Status ---
Server Run Status:        Started
Open Connections:         1

          --- Server Details ---
Host Name:                fedora.example.com

Administrative Users:     cn=Directory Manager

Installation Path:        /opt/opendj

Version:                  OpenDJ 3.5.3

Java Version:             version

Administration Connector: Port 4444 (LDAPS)


          --- Connection Handlers ---

Address:Port : Protocol               : State

-------------:------------------------:---------

--           : LDIF                   : Disabled

0.0.0.0:161  : SNMP                   : Disabled

0.0.0.0:389  : LDAP (allows StartTLS) : Enabled

0.0.0.0:636  : LDAPS                  : Enabled

0.0.0.0:1689 : JMX                    : Disabled

0.0.0.0:8080 : HTTP                   : Disabled


          --- Data Sources ---
Base DN:     dc=example,dc=com
Backend ID:  userRoot
Entries:     2002
Replication: 
```
  
By default OpenDJ starts in run levels 2, 3, 4, and 5:

```bash
# chkconfig --list | grep opendj
...
opendj         0:off    1:off    2:on    3:on    4:on    5:on    6:off
```

## To Install OpenDJ Directory Server With a Properties File

## To Move Data from a PDB Backend to a JE Backend

## To Install OpenDJ REST to LDAP Gateway

## To Install OpenDJ REST to LDAP Gateway (3.0)

## To Install OpenDJ DSML gateway

# Upgrading to OpenDJ from old version
## Before You Upgrade
## To Upgrade to OpenDJ
### Upgrading to OpenDJ
## To Upgrade Replicated Servers
## To Add a New Replica to an Existing Topology
## To Upgrade OpenDJ REST to LDAP Gateway
## To Upgrade OpenDJ DSML Gateway

# Removing OpenDJ Servers
## To Remove OpenDJ With the GUI Uninstaller
## To Uninstall OpenDJ From the Command-Line
## To Uninstall the Debian Package
## To Uninstall the RPM Package
