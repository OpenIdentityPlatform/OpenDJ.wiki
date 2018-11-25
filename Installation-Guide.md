# Installing OpenDJ Servers
This chapter covers installation of OpenDJ server software and includes the following procedures:

* [To Prepare For Installation](#to-prepare-for-installation)
* [To Install OpenDJ Directory Server With the GUI](#to-install-opendj-directory-server-with-the-gui)
* [To Start OpenDJ Control Panel](#to-start-opendj-control-panel)
* [To Separate OpenDJ Directory Server Tools From Data](#to-separate-opendj-directory-server-tools-from-data)
* [To Install OpenDJ Directory Server From the Command-Line](#to-install-opendj-directory-server-from-the-command-line)
* [To Install From the Debian Package](#to-install-from-the-debian-package)
* [To Install From the RPM Package](#to-install-from-the-rpm-package)
* [To Install OpenDJ Directory Server With a Properties File](#to-install-opendj-directory-server-with-a-properties-file)
* [To Move Data from a PDB Backend to a JE Backend](#to-move-data-from-a-pdb-backend-to-a-je-backend)
* [To Install OpenDJ REST to LDAP Gateway](#to-install-opendj-rest-to-ldap-gateway)
* [To Install OpenDJ REST to LDAP Gateway (3.0)](#to-install-opendj-rest-to-ldap-gateway-30)
* [To Install OpenDJ DSML gateway](#to-install-opendj-dsml-gateway)

## To Prepare For Installation
* Make sure you have a required Java environment installed as described in [[Java Environment]].

If your default Java environment is not appropriate, set **OPENDJ_JAVA_HOME** to the path to the correct Java environment, or set **OPENDJ_JAVA_BIN** to the absolute path of the java command. The **OPENDJ_JAVA_BIN** environment variable is useful if you have both 32-bit and 64-bit versions of the Java environment installed, and want to make sure you use the 64-bit version.

* Prevent antivirus and intrusion detection systems from interfering with OpenDJ directory server.

Antivirus and intrusion detection systems that do a deep inspection of database files are not compatible with OpenDJ directory server. Disable antivirus and intrusion detection systems, or at least prevent them from operating on OpenDJ directory server files.

* [Download OpenDJ](https://github.com/OpenIdentityPlatform/OpenDJ/releases) community software releases through the Open Identity Platform Community site. Open Identity Platform Community releases are thoroughly validated builds for Open Identity Platform  Community customers who run OpenDJ in production deployments, and for those who want to try or test with release builds.

The following OpenDJ X.Y.Z server software is available:
***
**opendj-X.Y.Z.zip**

Cross-platform OpenDJ directory server installation files.
***
**opendj_X.Y.Z-1_all.deb**

OpenDJ directory server native package for Debian and related Linux distributions.
***
**opendj-X.Y.Z-1.noarch.rpm**

OpenDJ directory server native package for Red Hat and related Linux distributions.
***
**opendj-dsml-servlet-X.Y.Z.war**

Cross-platform OpenDJ DSML gateway web archive
***
**opendj-rest2ldap-servlet-X.Y.Z.war**

Cross-platform OpenDJ REST to LDAP gateway web archive
***
**Note**

* If you plan to install OpenDJ DSML gateway or OpenDJ REST to LDAP gateway, make sure you have an appropriate application server installed.

For a list of supported application servers, see [[Java Environment]].

* If you plan to configure SSL or TLS to secure network communications between the server and client applications, get a properly signed digital certificate that your client applications recognize, such as one that fits with your organization's PKI or one provided by a recognized certificate authority.

To use the certificate during installation, the certificate must be located in a keystore provided with Java (JKS, JCEKS, PKCS#12), or on a PKCS#11 token. To import a signed certificate into a keystore, use the Java keytool command.

For details see [[Preparing For Secure Communications]].

## To Install OpenDJ Directory Server With the GUI
The OpenDJ setup command launches a wizard that lets you install OpenDJ directory server through a GUI.

**Note**
> If your environment picks up an old installation of Java, installation can fail. You might see an application error due to an old Java version.

After completing the steps in [To Prepare For Installation](#to-prepare-for-installation), follow these steps:

Unzip opendj-X.Y.Z.zip, and then run the `setup command`, described in [setup](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/setup-1.html).

When you unzip `opendj-X.Y.Z.zip`, a top-level `opendj directory` is created in the directory where you unzipped the file. On Windows systems if you unzip `opendj-X.Y.Z.zip`, with Right-Click > Extract All, be sure to remove the trailing `opendj-X.Y.Z` directory from the folder you specify.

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

Figure A, [[OpenDJ Control Panel]] shows the top-level window with status information. OpenDJ control panel manages directory data, LDAP schema, indexes, monitoring, and JVM runtime options through a GUI.

_**Figure A OpenDJ Control Panel**_

![OpenDJ Control Panel](images/OpenDJ-Control-Panel.png)

## To Start OpenDJ Control Panel
You might close OpenDJ control panel, or decide to start it later after closing the setup wizard:

* To launch OpenDJ control panel, run the **`control-panel`** command, described in [control-panel](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/control-panel-1.html).

Depending on your host system, this command is one of the following:

* (Linux|UNIX) **`/path/to/opendj/bin/control-panel`**

* (Windows) **`C:\path\to\opendj\bat\control-panel.bat`**

## To Separate OpenDJ Directory Server Tools From Data
The OpenDJ directory server **`setup`** command starts with OpenDJ tools and libraries distributed with the software, and generates the configuration files, log files, and data files required to run the server and to hold directory data. By default, all the files are co-located. Optionally, you can choose to put the data files in a different location from the tools and server libraries. After OpenDJ server tools and libraries are installed, but before the **`setup`** command is run, an `instance.loc` file can be used to set a different location for the configuration, logs, and data files.

**Important**
>You cannot use a single set of server tools for multiple servers.

>Tools for starting and stopping the server process, for example, work with a single configured server. They do not have a mechanism to specify an alternate server location.

>If you want to set up another server after running the **`setup`** command, install another set of tools and libraries.

Follow these steps to put the configuration, logs, and data files in a different location:

* Before running the **`setup`** command, create an `instance.loc` file to identify the location.

The **`setup`** command tries to read `instance.loc` in the same directory as the **`setup`** command, such as `/path/to/opendj/`.

The `instance.loc` file contains a single line identifying either the absolute location, such as `/path/to/server`, or the location relative to the `instance.loc` file.

* Run the **`setup`** command to complete OpenDJ directory server installation.

The directories for the server configuration, logs, and data files are located in the directory identified in the `instance.loc` file.

## To Install OpenDJ Directory Server From the Docker container
see [Run OpenDJ from Docker](https://hub.docker.com/r/openidentityplatform/opendj/)

## To Install OpenDJ Directory Server From the Command-Line
The OpenDJ **`setup --cli`** command launches a command-line installation that is interactive by default. After completing the steps in [To Prepare For Installation](#to-prepare-for-installation), follow these steps:

* Unzip `opendj-X.Y.Z.zip` in the file system directory where you want to install the server.

The **`setup`** command, described in [setup](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/setup-1.html), uses the directory where you unzipped the files as the installation directory, and does not ask you where to install OpenDJ directory server. Therefore, if you want to install elsewhere on the file system, unzip the files in that location.

When you unzip `opendj-X.Y.Z.zip`, a top-level `opendj` directory is created in the directory where you unzipped the file. On Windows systems if you unzip `opendj-X.Y.Z.zip`, with Right-Click > Extract All, be sure to remove the trailing `opendj-X.Y.Z` directory from the folder you specify.

* Run the **`setup --cli`** command found in the `/path/to/opendj` directory.

This command starts the setup program in interactive mode on the command-line, prompting you for each option. Alternatively, use additional **`setup`** options to specify values for the options you choose during interactive mode, thus scripting the installation process. See **`setup --help`** and the notes below.

To perform a non-interactive, silent installation, provide all the options to configure OpenDJ, and then also use the `-n` or `--no-prompt` option.

The **`setup`** command without the `--cli` option runs the GUI installer.

The following example shows interactive installation of OpenDJ directory server:

```bash
 $ /path/to/opendj/setup --cli
READ THIS SOFTWARE LICENSE AGREEMENT CAREFULLY. BY DOWNLOADING OR INSTALLING
THE OPEN IDENTITY PLATFORM COMMUNITY SOFTWARE, YOU, ON BEHALF OF YOURSELF AND YOUR COMPANY, AGREE TO
BE BOUND BY THIS SOFTWARE LICENSE AGREEMENT. IF YOU DO NOT AGREE TO THESE
TERMS, DO NOT DOWNLOAD OR INSTALL THE OPEN IDENTITY PLATFORM COMMUNITY SOFTWARE.

...

Please read the License Agreement above.
You must accept the terms of the agreement before continuing with the
installation.
Accept the license (Yes/No) [No]:Yes

What would you like to use as the initial root user DN for the Directory
Server? [cn=Directory Manager]:
Please provide the password to use for the initial root user:
Please re-enter the password for confirmation:

Provide the fully-qualified directory server host name that will be used when
generating self-signed certificates for LDAP SSL/StartTLS, the administration
connector, and replication [opendj.example.com]:

On which port would you like the Directory Server to accept connections from
LDAP clients? [1389]:

On which port would you like the Administration Connector to accept
connections? [4444]:

Do you want to create base DNs in the server? (yes / no) [yes]:

Provide the backend type:

    1)  JE Backend
    2)  PDB Backend

Enter choice [1]: 2

Provide the base DN for the directory data: [dc=example,dc=com]:

Options for populating the database:

    1)  Only create the base entry
    2)  Leave the database empty
    3)  Import data from an LDIF file
    4)  Load automatically-generated sample data

Enter choice [1]: 3

Please specify the path to the LDIF file containing the data to import:
/path/to/Example.ldif

Do you want to enable SSL? (yes / no) [no]:

Do you want to enable Start TLS? (yes / no) [no]:

Do you want to start the server when the configuration is completed? (yes /
no) [yes]:


Setup Summary
=============
LDAP Listener Port:            1389
Administration Connector Port: 4444
JMX Listener Port:
LDAP Secure Access:            disabled
Root User DN:                  cn=Directory Manager
Directory Data:                Create New Base DN dc=example,dc=com.
Base DN Data: Import Data from LDIF File (/path/to/Example.ldif)

Start Server when the configuration is completed


What would you like to do?

    1)  Set up the server with the parameters above
    2)  Provide the setup parameters again
    3)  Print equivalent non-interactive command-line
    4)  Cancel and exit

Enter choice [1]:

See /var/.../opendj-setup...log for a detailed log of this operation.

Configuring Directory Server ..... Done.
Importing LDIF file /path/to/Example.ldif ........... Done.
Starting Directory Server ........... Done.

To see basic server configuration status and configuration you can launch \
/path/to/opendj/bin/status
```
Notes on the options follow:
***

**Initial root user DN**

The root user Distinguished Name (DN) identifies a user who can perform all operations allowed for the server, called root user due to the similarity to the UNIX root user.

The default, `cn=Directory Manager`, is a well-known name. For additional protection, use a different name.
***

**Initial root user password**

The root user will use simple, password-based authentication. Later you can limit cleartext access to avoid snooping, but for now use a strong password here unless this is a throwaway server.
***

**Fully qualified directory server host name**

OpenDJ uses fully qualified host name in self-signed certificates and for identification when you use replication.

If you are installing a single server temporarily for evaluation, and are not concerned about replication and whether self-signed certificates can be trusted, then you can use an FQDN such as `localhost.localdomain`.

Otherwise, use an FQDN that other hosts can resolve to reach your server.
***

**LDAP port**

The default for LDAP is 389.

If you are working as a user who cannot open port 389, setup suggests 1389 by default.
***

**Administration port**

The default is 4444.

This is the service port used to configure the server and to run tasks.
***

**Create base DNs**

You need a base DN, such as `dc=example,dc=com`, to add directory data. If you already have LDIF, the base DN you want is the DN suffix common to all entries in your LDIF.

When you choose to create a base DN, the **`setup`** command also prompts you for a backend type, which identifies the implementation of the repository that holds your data.

Later you can add more base DNs if your data belongs in more than one suffix.
***

**Import LDIF**

LDAP data interchange format (LDIF) is the standard text format for expressing LDAP data.

If you have LDIF already, one reason you might not want to import the data right away is because your data uses attributes not defined in the default schema. Add schema definitions after installation, and then import from LDIF.

If you have a large data set to import, also increase the import cache size, which you can do by passing a Java properties file. You might also prefer to perform data import offline.
***

**Enable SSL and TLS**

Enabling SSL or TLS lets you protect the network traffic between directory clients and your server:

**SSL**

SSL requires its own, separate port for LDAPS traffic.

The default port for LDAPS is 636.

If you are working as a user who cannot open port 636, setup suggests 1636 by default.

**TLS**

TLS lets you use StartTLS to negotiate a secure connection between a client and server, starting from the same server port you configured for LDAP.

**X.509 certificates**

The digital certificate you need for SSL and TLS can be self-signed and created while you are working. Remember that client applications view self-signed certificates like fake IDs, and so do not trust them.

Self-signed certificates for externally facing ports facilitate testing, but are not intended for production use.

***
**Start the server**
If you do not start the server during installation, you can use the **`/path/to/opendj/bin/start-ds`** command later.

***

* Run the **`status`** command, described in [status](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/status-1.html), to make sure your OpenDJ server is working as expected as shown in the following example:

```bash
$ /path/to/opendj/bin/status

>>>> Specify OpenDJ LDAP connection parameters

Administrator user bind DN [cn=Directory Manager]:

Password for user 'cn=Directory Manager':

          --- Server Status ---
Server Run Status:        Started
Open Connections:         1

          --- Server Details ---
Host Name:                opendj.example.com
Administrative Users:     cn=Directory Manager
Installation Path:        /path/to/opendj
Version:                  OpenDJ X.Y.Z
Java Version:             version
Administration Connector: Port 4444 (LDAPS)

          --- Connection Handlers ---
Address:Port : Protocol : State
-------------:----------:---------
--           : LDIF     : Disabled
0.0.0.0:161  : SNMP     : Disabled
0.0.0.0:636  : LDAPS    : Disabled
0.0.0.0:1389 : LDAP     : Enabled
0.0.0.0:1689 : JMX      : Disabled

          --- Data Sources ---
Base DN:     dc=example,dc=com
Backend ID:  userRoot
Entries:     160
Replication: Disabled
```

**Note**
> You can install OpenDJ in unattended and silent fashion, too. See [To Install OpenDJ Directory Server With a Properties File](#to-install-opendj-directory-server-with-a-properties-file).

## To Install From the Debian Package
On Debian and related Linux distributions such as Ubuntu, you can install OpenDJ directory server from the Debian package:

* (Optional) Before you install OpenDJ, install a Java runtime environment if none is installed yet:

```bash
$ sudo apt-get install default-jre
```

* Install the OpenDJ directory server package:

```bash
$ sudo dpkg -i opendj_X.Y.Z-1_all.deb
Selecting previously unselected package opendj.
(Reading database ... 185569 files and directories currently installed.)
Unpacking opendj (from opendj_X.Y.Z-1_all.deb) ...

Setting up opendj (X.Y.Z) ...
 Adding system startup for /etc/init.d/opendj ...
   /etc/rc0.d/K20opendj -> ../init.d/opendj
   /etc/rc1.d/K20opendj -> ../init.d/opendj
   /etc/rc6.d/K20opendj -> ../init.d/opendj
   /etc/rc2.d/S20opendj -> ../init.d/opendj
   /etc/rc3.d/S20opendj -> ../init.d/opendj
   /etc/rc4.d/S20opendj -> ../init.d/opendj
   /etc/rc5.d/S20opendj -> ../init.d/opendj

Processing triggers for ureadahead ...
ureadahead will be reprofiled on next reboot
```

The Debian package installs OpenDJ directory server in the `/opt/opendj` directory, generates service management scripts, adds documentation files under `/usr/share/doc/opendj`, and adds man pages under `/opt/opendj/share/man`.

The files are owned by root by default, making it easier to have OpenDJ listen on ports 389 and 636.

* Configure OpenDJ directory server by using the command **`sudo /opt/opendj/setup`**:

```bash

$ sudo /opt/opendj/setup --cli
...
To see basic server configuration status and configuration you can launch
 /opt/opendj/bin/status
```

**(Optional) Check OpenDJ directory server status:**

```bash
$ service opendj status
$opendj status: > Running.
$ sudo /opt/opendj/bin/status



>>>> Specify OpenDJ LDAP connection parameters

Administrator user bind DN [cn=Directory Manager]:

Password for user 'cn=Directory Manager':

          --- Server Status ---
Server Run Status:        Started
Open Connections:         1

          --- Server Details ---
Host Name:                ubuntu.example.com
Administrative Users:     cn=Directory Manager
Installation Path:        /opt/opendj
Version:                  OpenDJ X.Y.Z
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

## To Install From the RPM Package
On Red Hat and related Linux distributions such as Fedora and CentOS, you can install OpenDJ directory server from the RPM package:

* Log in as superuser to install the software:

```bash
$ su
Password:
#
```

* Before you install OpenDJ, install a Java runtime environment if none is installed yet.

You might need to download an RPM to install the Java runtime environment, and then install the RPM by using the **`rpm`** command:

```bash
# rpm -ivh jre-*.rpm
```

* Install the OpenDJ directory server package:

```bash
# rpm -i opendj-X.Y.Z-1.noarch.rpm
Pre Install - initial install
Post Install - initial install

#
```

The RPM package installs OpenDJ directory server in the `/opt/opendj` directory, generates service management scripts, and adds man pages under `/opt/opendj/share/man`.

The files are owned by root by default, making it easier to have OpenDJ listen on ports 389 and 636.

* Configure OpenDJ directory server by using the command **`/opt/opendj/setup`**:

```bash
# /opt/opendj/setup --cli
...
To see basic server configuration status and configuration you can launch
 /opt/opendj/bin/status
```

* (Optional) Check OpenDJ directory server status:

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

Version:                  OpenDJ X.Y.Z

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
You can install OpenDJ directory server by using the **`setup`** command with a properties file.

Property names correspond to the option names, but without leading dashes. Options that take no arguments become boolean properties as in the following example:

```bash
enableStartTLS=true
```

If you use a properties file with multiple tools, prefix the property name with the tool name followed by a dot (.), in the following example:

```bash
setup.rootUserPasswordFile=/tmp/pwd.txt
```

The following steps demonstrate use of a properties file as part of a scripted installation process:

* Prepare your properties file.

This procedure uses the following example properties file:

```bash
#
# Sample properties file to set up OpenDJ directory server
#
hostname                        =opendj.example.com
ldapPort                        =1389
generateSelfSignedCertificate   =true
enableStartTLS                  =true
ldapsPort                       =1636
jmxPort                         =1689
adminConnectorPort              =4444
rootUserDN                      =cn=Directory Manager
rootUserPassword                =password
baseDN                          =dc=example,dc=com
ldifFile                        =/net/install/dj/Example.ldif
#sampleData                     =2000
```

If you have multiple servers to install, consider scripting creation of the properties files.

* Prepare an installation script:

```bash
$ cat /net/install/dj/1/setup.sh
#!/bin/sh

unzip -d /path/to /net/install/dj/opendj-X.Y.Z.zip && cd /path/to/opendj
./setup --cli --propertiesFilePath /net/install/dj/1/setup.props \
  --acceptLicense --no-prompt
```

The properties file contains only installation options, and does not fully configure OpenDJ directory server.

If you also want your script to configure OpenDJ directory server, follow a successful run of the **`setup`** command with **`dsconfig`** commands to configure the server. To run a series of configuration commands as a batch using the **`dsconfig`** command, use either the `--batchFilePath` _file_ option, where _file_ contains the configuration commands, or the `--batch` option to read from standard input as in the following example that creates a backend and sets up indexes:

```bash
/path/to/opendj/bin/dsconfig \
 --port 4444 \
 --hostname opendj.example.com \
 --bindDN "cn=Directory Manager" \
 --bindPassword password \
 --no-prompt \
 --trustAll \
 --batch <<END_OF_COMMAND_INPUT
 create-backend        --backend-name newBackend \
                       --type pdb \
                       --set base-dn:"dc=example,dc=org" \
                       --set db-cache-percent:20 \
                       --set enabled:true
 create-backend-index  --backend-name newBackend \
                       --type generic \
                       --set index-type:equality \
                       --set index-type:substring \
                       --index-name cn
 create-backend-index  --backend-name newBackend \
                       --type generic \
                       --set index-type:equality \
                       --set index-type:substring \
                       --index-name sn
 create-backend-index  --backend-name newBackend \
                       --type generic \
                       --set index-type:equality \
                       --index-name uid
 create-backend-index  --backend-name newBackend \
                       --type generic \
                       --set index-type:equality \
                       --set index-type:substring \
                       --index-name mail
END_OF_COMMAND_INPUT
```

* Run your installation script:

```bash
$ /net/install/dj/1/setup.sh
Archive:  /net/install/dj/opendj-X.Y.Z.zip
   creating: /path/to/opendj
...
  inflating: /path/to/opendj/setup
  inflating: /path/to/opendj/uninstall
  inflating: /path/to/opendj/upgrade

READ THIS SOFTWARE LICENSE AGREEMENT CAREFULLY. BY DOWNLOADING OR INSTALLING
THE OPEN IDENTITY PLATFORM COMMUNITY SOFTWARE, YOU, ON BEHALF OF YOURSELF AND YOUR COMPANY, AGREE TO
BE BOUND BY THIS SOFTWARE LICENSE AGREEMENT. IF YOU DO NOT AGREE TO THESE
TERMS, DO NOT DOWNLOAD OR INSTALL THE OPEN IDENTITY PLATFORM COMMUNITY SOFTWARE.

...

Do you accept the License Agreement?yes
See /var/folders/.../opendj-setup-....log for a detailed log of this operation.

Configuring Directory Server ..... Done.
Configuring Certificates ..... Done.
Importing LDIF file /net/install/dj/Example.ldif ....... Done.
Starting Directory Server ....... Done.

To see basic server configuration status and configuration you can launch
 /path/to/opendj/bin/status
```

At this point you can use OpenDJ directory server, or you can perform additional configuration.

## To Move Data from a PDB Backend to a JE Backend
Although the **`dsconfig`** command does not provide a way to change a database backend type, you can move data from a PDB Backend to a JE Backend as demonstrated by the script shown in [[Example Script for Changing a PDB Backend to a JE Backend]]. Alternatively, follow these steps:

* List the indexes configured for the PDB backend.

The following example shows indexes for a `userRoot` PDB backend:

```bash

$ dsconfig \
 list-backend-indexes \
 --port 4444 \
 --hostname opendj.example.com \
 --bindDN "cn=Directory Manager" \
 --bindPassword password \
 --backend-name userRoot \
 --no-prompt \
 --trustAll
Backend Index    : index-type          : index-entry-limit : index-extensible-matching-rule : confidentiality-enabled
-----------------:---------------------:-------------------:--------------------------------:------------------------
aci              : presence            : 4000              : -                              : false
cn               : equality, substring : 4000              : -                              : false
ds-sync-conflict : equality            : 4000              : -                              : false
ds-sync-hist     : ordering            : 4000              : -                              : false
entryUUID        : equality            : 4000              : -                              : false
givenName        : equality, substring : 4000              : -                              : false
mail             : equality, substring : 4000              : -                              : false
member           : equality            : 4000              : -                              : false
objectClass      : equality            : 4000              : -                              : false
sn               : equality, substring : 4000              : -                              : false
telephoneNumber  : equality, substring : 4000              : -                              : false
uid              : equality            : 4000              : -                              : false
uniqueMember     : equality            : 4000              : -                              : false
```

* Export the data in the PDB backend to LDIF.

For instructions, see [[Importing and Exporting Data]].

* Delete the PDB backend.

For instructions, see [[Deleting a Database Backend]].

* Create a JE backend.

For instructions, see [[Creating a New Database Backend]].

* Create the same indexes for the JE backend that were present in the PDB backend.

For instructions, see [[Configuring and Rebuilding Indexes]].

* Import the data from LDIF into the JE backend.

### Example Script for Changing a PDB Backend to a JE Backend
The following Bash script demonstrates how to change a PDB backend to a JE Backend:

```bash
#!/usr/bin/env bash
#
# The contents of this file are subject to the terms of the Common Development and
# Distribution License (the License). You may not use this file except in compliance with the
# License.
#
# You can obtain a copy of the License at legal-notices/CDDLv1.0.txt. See the License for the
# specific language governing permission and limitations under the License.
#
# When distributing Covered Software, include this CDDL Header Notice in each file and include
# the License file at legal-notices/CDDLv1.0.txt. If applicable, add the following below the CDDL
# Header, with the fields enclosed by brackets [] replaced by your own identifying
# information: "Portions Copyright [year] [name of copyright owner]".
#
# Copyright 2017-2018 Forgerock AS.
#
if test $# -ne 1
then
  echo "Usage: $0 backendID"
  echo "Migrate a PDB backend to a JE backend with all the data."
  echo "Run this script from the server base directory, such as /path/to/opendj."
  exit 1
fi

# Check that the server is stopped.
echo "Verifying that the server is stopped..."
./bin/status -n -s > /dev/null
if test $? -ne 0
then
  echo "The Directory Server must be stopped to migrate a backend."
  echo "Please stop the server and relaunch the script."
  exit 1
fi
echo ""

# Check for instance.loc.
LOC=.
if [ -f ./instance.loc ]
then
  LOC=`cat ./instance.loc`
elif [ -f /etc/opendj/instance.loc ]
then
  LOC=`cat /etc/opendj/instance.loc`
fi

# Check the backendID.
echo "Verifying the backend $1"
DN=`./bin/ldifsearch --ldifFile "$LOC"/config/config.ldif "(&(objectclass=ds-cfg-pdb-backend)(ds-cfg-backend-id=$1))" dn | grep "^dn:"`
if [ -z "$DN" ]
then
  echo "Could not find a PDB backend with this name. Exiting."
  exit 2
fi

echo "Exporting data to /tmp/data_$$"
# Export data from the PDB backend.
./bin/export-ldif -n "$1" -l /tmp/data_$$
if test $? -ne 0
then
  echo "Export from PDB failed."
  exit 3
fi

echo "Updating configuration"
# Change the PDB backend configuration to a JE backend configuration.
cat > /tmp/changes_$$ << EOF
$DN
changetype: modify
delete: objectClass
objectClass: ds-cfg-pdb-backend
-
add: objectClass
objectClass: ds-cfg-je-backend
-
replace: ds-cfg-java-class
ds-cfg-java-class: org.opends.server.backends.jeb.JEBackend
EOF

./bin/ldifmodify --targetLDIF "$LOC"/config/config.ldif.$$ --sourceLDIF "$LOC"/config/config.ldif --changesLDIF /tmp/changes_$$
if test $? -ne 0
then
  echo "Modifications failed. Restoring the original configuration"
  rm /tmp/changes_$$
  exit 4
fi

cp "$LOC"/config/config.ldif.$$ "$LOC"/config/config.ldif
echo "Configuration updates done."
echo "Importing data..."
# Import the data into the JE backend.
./bin/import-ldif -n $1 -l /tmp/data_$$
if test $? -ne 0
then
  echo "Importing data failed."
  echo "The exported data file is /tmp/data_$$"
  exit 5
fi
echo "Backend $1 converted successfully from PDB to JE."
rm /tmp/data_$$
rm /tmp/changes_$$
rm "$LOC"/config/config.ldif.$$
```

## To Install OpenDJ REST to LDAP Gateway
The OpenDJ REST to LDAP gateway functions as a web application in a web application container, running independently of OpenDJ. Alternatively, you can use the HTTP connection handler in OpenDJ directory server. For instructions see [[To Set Up REST Access to User Data]].

You configure the gateway to access your directory service by editing configuration files in the deployed web application:
***

**`WEB-INF/classes/config.json`**

This file defines how the gateway connects to LDAP directory servers, and how user identities extracted from HTTP requests map to LDAP user identities.

For details, see [[Gateway Configuration File]].
***

**`WEB-INF/classes/logging.properties`**

This file defines logging properties, and can be used when the gateway runs in Apache Tomcat.
***

**`WEB-INF/classes/rest2ldap/rest2ldap.json`**

This file defines which LDAP features the gateway uses.

For details, see [[Gateway REST2LDAP Configuration File]].
***

**`WEB-INF/classes/rest2ldap/endpoints/api/example-v1.json`**

This file defines JSON resource to LDAP entry mappings.

You can edit this file, and define additional files for alternative APIs and versions of APIs. For details, see [[Mapping Configuration File]].
***

Follow these steps to install the OpenDJ REST to LDAP gateway:

* Deploy `opendj-rest2ldap-servlet-X.Y.Z.war` according to the instructions for your application server.

* Edit the configuration files in the deployed gateway web application.

At minimum adjust the following configuration settings in `WEB-INF/classes/config.json:`

`primaryLDAPServers:` Set to the correct directory server host names and port numbers.

`authentication:` Set to the correct simple bind credentials.

The LDAP account used to authenticate needs to perform proxied authorization as described in [[Configuring Proxied Authorization]].

The default sample configuration configuration is built to work with generated example data and also the sample content in [[Example.ldif]]. If your data is different, then you must also change the JSON resource to LDAP entry mapping settings, described in [[Mapping Configuration File]].

For details regarding the configuration, see [[REST to LDAP Configuration]].

When connecting to directory servers over LDAPS or LDAP and StartTLS, you can configure the trust manager to use a file-based truststore for server certificates that the gateway should trust. This allows the gateway to validate server certificates signed, for example, by a Certificate Authority not recognized by the Java environment when setting up LDAPS or StartTLS connections. See [[Preparing For Secure Communications]] for an example of how to use the Java **`keytool`** command to import a server certificate into a truststore file.

* (Optional) If necessary, adjust the log level.

Log levels are defined in [[java.util.logging.Level]].

By default, the log level is set to `INFO`, and the gateway logs HTTP request-related messages. To have the gateway log LDAP request-related messages, set the log level to `FINEST` in one of the following ways:

If the REST to LDAP gateway runs in Apache Tomcat, edit `WEB-INF/classes/logging.properties` to set `org.forgerock.opendj.rest2ldap.level = FINEST`. For details on Tomcat's implementation of the logging API, see [[Logging in Tomcat]].

Messages are written to `CATALINA_BASE/logs/rest2ldap.yyyy-MM-dd.log`.

If the REST to LDAP gateway runs in Jetty, make sure you set the log level system property when starting Jetty: `-Dorg.forgerock.opendj.rest2ldap.level=FINEST`.

Messages are written to the Jetty log.

* Restart the REST to LDAP gateway or the application server to make sure the configuration changes are taken into account.

* Make sure that your directory server is running, and then check that the gateway is connecting correctly.

The following command reads Babs Jensen's entry through the gateway to a directory server holding data from `Example.ldif`. In this example, the gateway is deployed under `/rest2ldap`:

```bash
$ curl http://bjensen:hifalutin@opendj.example.com:8080/rest2ldap/api/users/bjensen
{
  "_id" : "bjensen",
  "_rev" : "0000000084ebc394",
  "_schema" : "frapi:opendj:rest2ldap:posixUser:1.0",
  "_meta" : { },
  "userName" : "bjensen@example.com",
  "displayName" : [ "Barbara Jensen", "Babs Jensen" ],
  "name" : {
    "givenName" : "Barbara",
    "familyName" : "Jensen"
  },
  "description" : "Original description",
  "contactInformation" : {
    "telephoneNumber" : "+1 408 555 1862",
    "emailAddress" : "bjensen@example.com"
  },
  "uidNumber" : "1076",
  "gidNumber" : "1000",
  "homeDirectory" : "/home/bjensen",
  "manager" : {
    "_id" : "trigden",
    "displayName" : "Torrey Rigden"
  }
}
```

If you generated example data, Babs Jensen's entry is not included. Instead, try a URL such as `http://user.0:password@opendj.example.com:8080/rest2ldap/api/users/user.0.`

## To Install OpenDJ REST to LDAP Gateway (3.0)
The OpenDJ REST to LDAP gateway functions as a web application in a web application container, running independently of OpenDJ. Alternatively, you can use the HTTP connection handler in OpenDJ directory server. For instructions see [[To Set Up REST Access to OpenDJ Directory Server]].

**Note**
> This procedure applies to OpenDJ REST to LDAP gateway 3.0. If you are using OpenDJ REST to LDAP gateway 3.5, see [[To Install OpenDJ REST to LDAP Gateway]].

You configure the gateway to access your directory service by editing the configuration `file opendj-rest2ldap-servlet.json` in the deployed OpenDJ REST to LDAP gateway web application:

* Deploy `opendj-rest2ldap-servlet-X.Y.Z-servlet.war` according to the instructions for your application server.

* Edit `opendj-rest2ldap-servlet.json` where you deployed the gateway web application.

The default JSON resource for the configuration includes both connection and authentication information, and also `mappings`. The `mappings` describe how the gateway translates between JSON and LDAP representations of directory data. The default `mappings` are built to work with generated example data and also the sample content in [[Example.ldif]].

At minimum adjust the following gateway configuration settings:

`primaryLDAPServers`: Set to the correct directory server host names and port numbers

`authentication`: Set to the correct simple bind credentials

`mappings`: Make sure these match the directory data

For details on the configuration see [[REST to LDAP Configuration]].

When connecting to directory servers over LDAPS or LDAP and StartTLS, you can configure the trust manager to use a file-based truststore for server certificates that the gateway should trust. This allows the gateway to validate server certificates signed, for example, by a Certificate Authority not recognized by the Java environment when setting up LDAPS or StartTLS connections. See [[Preparing For Secure Communications]] for an example of how to use the Java **`keytool`** command to import a server certificate into a truststore file.

* Restart the REST to LDAP gateway or the application server to make sure the configuration changes are taken into account.

* Make sure that your directory server is running, and then check that the gateway is connecting correctly.

The following command reads Babs Jensen's entry through the gateway to a directory server holding data from `Example.ldif`:

```bash
$ curl http://bjensen:hifalutin@opendj.example.com:8080/rest2ldap/users/bjensen
{
  "_rev" : "000000002ee3b764",
  "schemas" : [ "urn:scim:schemas:core:1.0" ],
  "contactInformation" : {
    "telephoneNumber" : "+1 408 555 1862",
    "emailAddress" : "bjensen@example.com"
  },
  "_id" : "bjensen",
  "name" : {
    "familyName" : "Jensen",
    "givenName" : "Barbara"
  },
  "userName" : "bjensen@example.com",
  "displayName" : "Barbara Jensen",
  "manager" : [ {
    "_id" : "trigden",
    "displayName" : "Torrey Rigden"
  } ]
}
```

If you generated example data, Babs Jensen's entry is not included. Instead, try a URL such as `http://user.0:password@opendj.example.com:8080/rest2ldap/users/user.0.`

## To Install OpenDJ DSML gateway
The OpenDJ DSML gateway functions as a web application in a web application container. The DSML gateway runs independently of OpenDJ directory server. You configure the gateway to access your directory service by editing the `ldap.host` and `ldap.port` parameters in the gateway `WEB-INF/web.xml` configuration file:

* Deploy `opendj-dsml-servlet-X.Y.Z.war` according to the instructions for your application server.

* Edit `WEB-INF/web.xml` to ensure the values for `ldap.host` and `ldap.port` are correct.

* Restart the web application container according to the instructions for your application server.

# Upgrading to OpenDJ from old version
If the OpenDJ directory server version is older than 2.6.0, you must upgrade your deployment to use at least OpenDJ directory server 2.6.0 before following the procedures in this chapter.

**Tip**
> With the migration of OpenDJ project code from Subversion to Git, the upgrade code has changed to no longer rely on Subversion revision numbers.

> As a result, upgrade from a nightly build is not guaranteed to work. Upgrade from one release to another works fine, as does upgrade from a release to a nightly build.

> As a workaround, rather than upgrading from a nightly build, install a new server alongside the existing server and use replication to bring the new server up to date before retiring the older server.

This chapter includes the following procedures and examples:

* [Before You Upgrade](#before-you-upgrade)
* [To Upgrade to OpenDJ X.Y](#to-upgrade-to-opendj-xy)
* [Example Upgrading to OpenDJ X.Y](#upgrading-to-opendj)
* [To Upgrade Replicated Servers](#to-upgrade-replicated-servers)
* [To Add a New Replica to an Existing Topology](#to-add-a-new-replica-to-an-existing-topology)
* [To Upgrade OpenDJ REST to LDAP Gateway](#to-upgrade-opendj-rest-to-ldap-gateway)
* [To Upgrade OpenDJ DSML Gateway](#to-upgrade-opendj-dsml-gateway)

## Before You Upgrade
* Prepare to perform the upgrade procedure as the user who owns the OpenDJ server files.

Make sure you have the credentials to run commands as the user who owns the server.

* (Optional) If OpenDJ directory server runs with Java 6, move to a newer version before continuing the upgrade process.

To move to a newer version, edit the `default.java-home` setting in the `opendj/config/java.properties` file, and then run the **`dsjavaproperties`** command.

* [Download OpenDJ](https://github.com/OpenIdentityPlatform/OpenDJ/releases) community software releases through the Open Identity Platform Community site. Open Identity Platform Community releases are thoroughly validated builds for Open Identity Platform  Community customers who run OpenDJ in production deployments, and for those who want to try or test with release builds.

* (Optional) If you are upgrading OpenDJ directory server on Windows, and OpenDJ is registered as a Windows service, disable OpenDJ as a Windows service before upgrade, as in the following example:

```bash
C:\path\to\opendj\bat> windows-service.bat --disableService
```

After upgrade, you can enable OpenDJ as a Windows service again.

* Make sure you perform a full backup of your current OpenDJ installation to revert if the upgrade fails.

Due to changes to the backup archive format, make sure you stop OpenDJ directory server and back up the file system directory where the current OpenDJ directory server is installed rather than creating a backup archive with the **`backup`** command.

## To Upgrade to OpenDJ X.Y
Before starting this procedure, follow the steps in [Before You Upgrade](#before-you-upgrade).

To upgrade to OpenDJ directory server installed from native packages (.deb, .rpm), use the command-line package management tools provided by the system.

**Note**
> OpenDJ directory server backend storage options have changed since OpenDJ previous version. The underlying implementation is based on an extensible architecture, allowing you to choose the backend storage type when you create a persistent backend for directory data.

> This procedure applies when you upgrade from OpenDJ previous version, retaining the same underlying backend storage. The configuration changes from a Local DB backend to a JE Backend, and the upgrade procedure migrates the underlying backend database. There is no need to export data to LDIF when following this procedure.

The following steps describe how to upgrade OpenDJ directory server installed from the cross-platform (.zip) delivery:

* Log in as the user who owns the current OpenDJ server.

* Stop the current OpenDJ server.

* (Optional) If you have not already backed up the current OpenDJ server, make a back up copy of the directory where OpenDJ is installed.

* Unpack the new files from the .zip delivery over the current server files.

* Run the **`upgrade`** command, described in [upgrade](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/uninstall-1.html), to bring OpenDJ configuration and application data up to date with the new binary and script files that you copied over the current server files.

By default, the **`upgrade`** command requests confirmation before making important configuration changes. For some potentially long-duration tasks, such as rebuilding indexes, the default choice is to defer the tasks until after upgrade. Tasks that are not performed during upgrade must generally be performed after upgrade but before you restart the server.

You can use the `--no-prompt` option to run the command non-interactively, with the `--acceptLicense` option to accept the license terms non-interactively.

When using the `--no-prompt` option, if the **`upgrade`** command cannot complete because it requires confirmation for a potentially very long or critical task, then it exits with an error and a message about how to finish making the changes. You can add the `--force` option to force a non-interactive upgrade to continue in this case, also performing long running and critical tasks.

* Start the upgraded OpenDJ server.

At this point the upgrade process is complete. See the resulting `upgrade.log` file for a full list of operations performed.

**Note**
> When you upgrade to OpenDJ X.Y from an OpenDJ X or earlier, the upgrade procedure leaves the HTTP connection handler disabled.

> The newer configuration supports inheritance and subsresources, but is not compatible with the previous configuration.

> You must rewrite your configuration to the version described in [[REST to LDAP Configuration]], and then reconfigure the server to use the new configuration. For details, see [[RESTful Client Access Over HTTP]].

* (Optional) If you are upgrading OpenDJ directory server on Windows, and you disabled OpenDJ as a Windows service in order to upgrade, enable OpenDJ as a Windows service again as in the following example:

```bash
C:\path\to\opendj\bat> windows-service.bat --enableService
```

### Upgrading to OpenDJ
The following example upgrades an OpenDJ 2.6.3 directory server, backing up the current server directory in case the upgrade process fails. In this example, the server properties are updated to use Java 8, and the Local DB backend is migrated to a JE backend:

```bash
$ cd /path/to/
$ sed -e "s/default.java-home=.*/default.java-home=\/path\/to\/jdk1.8/" \
 opendj/config/java.properties \
 > opendj/config/java.properties.new ; \
 mv opendj/config/java.properties.new opendj/config/java.properties
$ /path/to/opendj/bin/dsjavaproperties
$ /path/to/opendj/bin/stop-ds --quiet
... msg=The Directory Server is now stopped
$ zip -rq OpenDJ-backup.zip opendj/
$ unzip -o ~/Downloads/opendj-X.Y.Z.zip
$ /path/to/opendj/upgrade --acceptLicense

>>>> OpenDJ Upgrade Utility

 * OpenDJ will be upgraded from version 2.6.3.12667 to
 X.Y.Z.build-hash
 * See '/path/to/opendj/upgrade.log' for a detailed log of this operation

>>>> Preparing to upgrade

  OpenDJ X.Y.Z introduced changes to the JE backend configuration and database
  format. The upgrade will update all JE backend configurations, but will only
  migrate JE backend databases which are associated with *enabled* JE
  backends. It is very strongly recommended that any existing data has been
  backed up and that you have read the upgrade documentation before
  proceeding. Do you want to proceed with the upgrade? (yes/no) [no]: yes

  OpenDJ X.Y.Z changed the matching rule implementations. All indexes have to
  be rebuilt. This could take a long time to proceed. Do you want to launch
  this process automatically at the end of the upgrade? (yes/no) [no]: yes

  OpenDJ X.Y.Z improved the replication changelog storage format. As a
  consequence, the old changelog content of the current replication server
  will be erased by the upgrade. The new changelog content will be
  automatically reconstructed from the changelog of other replication servers
  in the topology. After the upgrade, dsreplication reset-change-number can be
  used to reset the changelog change-number of the current replication server
  to match another replication server. Do you want to proceed with the
  upgrade? (yes/no) [no]: yes

  The upgrade is ready to proceed. Do you wish to continue? (yes/no) [yes]:


>>>> Performing upgrade

  Changing matching rule for 'userCertificate' and 'caCertificate' to
  CertificateExactMatch...............................................   100%
  Configuring 'CertificateExactMatch' matching rule...................   100%
  Replacing schema file '03-pwpolicyextension.ldif'...................   100%
  Removing 'dc=replicationchanges' backend............................   100%
  Removing ACI for 'dc=replicationchanges'............................   100%
  Adding default privilege 'changelog-read' to all root DNs...........   100%
  Adding PKCS5S2 password storage scheme configuration................   100%
  Rerunning dsjavaproperties..........................................   100%
  Updating ds-cfg-java-class attribute in File-Based Debug Logger.....   100%
  Deleting ds-cfg-default-debug-level attribute in File-Based Debug
  Logger..............................................................   100%
  Updating ds-cfg-default-severity attribute in File-Based Error
  Logger..............................................................   100%
  Updating ds-cfg-override-severity attribute in Replication Repair
  Logger..............................................................   100%
  Removing config for 'Network Groups'................................   100%
  Removing config for 'Workflows'.....................................   100%
  Removing config for 'Workflow Elements'.............................   100%
  Removing config for 'Network Group Plugin'..........................   100%
  Removing config for 'Extensions'....................................   100%
  Removing config for 'File System Entry Cache'.......................   100%
  Removing config for 'Entry Cache Preload'...........................   100%
  Removing file '/path/to/opendj/bin/dsframework'.....................   100%
  Removing file '/path/to/opendj/bat/dsframework.bat'.................   100%
  Migrating JE backend 'userRoot'.....................................   100%
  Convert local DB backends to JE backends............................   100%
  Convert local DB indexes to backend indexes.........................   100%
  Convert local DB VLV indexes to backend VLV indexes.................   100%
  Removing file '/path/to/opendj/bin/dbtest'..........................   100%
  Removing file '/path/to/opendj/bat/dbtest.bat'......................   100%
  Removing content of changelog in '/path/to/opendj/./changelogDb'
  directory...........................................................   100%
  Enable log file based replication changelog storage.................   100%
  Replacing schema file '02-config.ldif'..............................   100%
  Archiving concatenated schema.......................................   100%

>>>> OpenDJ was successfully upgraded from version 2.6.3.12667 to
X.Y.Z.build-hash


>>>> Performing post upgrade tasks

...

>>>> Post upgrade tasks complete

 * See '/path/to/opendj/upgrade.log' for a detailed log of this operation

$ /path/to/opendj/bin/start-ds --quiet
$
```

## To Upgrade Replicated Servers
**Important**
> The OpenDJ directory server upgrade process is designed to support a rolling (sequential) upgrade of replicated servers.

> Do not upgrade all replicated servers at once in parallel, as this removes all replication changelog data simultaneously, breaking replication.

For each server in the replication topology, follow these steps:

* Direct client application traffic away from the server to upgrade.

* Upgrade the server as described above.

* Direct client application traffic back to the upgraded server.

## To Add a New Replica to an Existing Topology
Newer OpenDJ servers have updates to LDAP schema that enable support for some new features. The newer schemas are not all compatible with older servers.

When adding a new server to a replication topology with older servers and following the instructions in [[Enabling Replication]], also follow these recommendations:

* Enable replication using the **`dsreplication`** command delivered with the new server.

* Use the `--noSchemaReplication` or the `--useSecondServerAsSchemaSource` option to avoid copying the newer schema to the older server.

It is acceptable to copy the older schema to the newer server, though it prevents use of new features that depend on newer schema.

* If some applications depend on Internet-Draft change numbers, [[To Align Draft Change Numbers]].

## To Upgrade OpenDJ REST to LDAP Gateway
* Rewrite your configuration to work with the new formats described in [[REST to LDAP Configuration]].

* Replace the gateway web application with the newer version, as for a fresh installation.

## To Upgrade OpenDJ DSML Gateway
* Replace the gateway web application with the newer version, as for a fresh installation.

# Removing OpenDJ Servers
This chapter includes the following procedures:

* [To Remove OpenDJ With the GUI Uninstaller](#to-remove-opendj-with-the-gui-uninstaller)
* [To Uninstall OpenDJ From the Command-Line](#to-uninstall-opendj-from-the-command-line)
* [To Uninstall the Debian Package](#to-uninstall-the-debian-package)
* [To Uninstall the RPM Package](#to-uninstall-the-rpm-package)

## To Remove OpenDJ With the GUI Uninstaller
* Run the **`uninstall`** command, described in [uninstall](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/uninstall-1.html).

(UNIX) Run **`/path/to/opendj/uninstall`**.

(Windows) Double-click `/path/to/opendj\uninstall.bat`.

(Mac OS X) Double-click `/path/to/opendj/Uninstall.app`.

The Uninstall Options screen appears.

* Select the components to remove in the Uninstall Options screen, and then click Uninstall to proceed.

* To complete the process, manually remove any remaining components indicated in the Finished screen.

## To Uninstall OpenDJ From the Command-Line
* Login as the user who installed and runs the server.

* Run the **`/path/to/opendj/uninstall --cli`** command.

This command starts the removal program in interactive mode on the command-line, prompting you for each option. Alternatively, use additional **`uninstall`** options to specify choices for the options. See **`uninstall --help`** for more information:

```bash
$ /path/to/opendj/uninstall --cli
Do you want to remove all components of the server or select the components to
remove?

    1)  Remove all components
    2)  Select the components to be removed

    q)  quit

Enter choice [1]:

The server is currently running and must be stopped before uninstallation can
continue.
Stop the Server and permanently delete the files? (yes / no) [yes]:

Stopping Directory Server ..... Done.
Deleting Files under the Installation Path ..... Done.

The Uninstall Completed Successfully.
To complete the uninstallation, you must delete manually the following files
and directories:
/path/to/opendj/lib
See /var/....log for a detailed log of this operation.

If the command output tells you to delete files manually, then remove those remaining files to complete the process:

$ rm -rf /path/to/opendj
```

## To Uninstall the Debian Package
When you uninstall the Debian package from the command-line, OpenDJ directory server is stopped if it is running:

* Remove the package from your system:

```bash
$ sudo dpkg -r opendj
(Reading database ... 185725 files and directories currently installed.)
Removing opendj ...
*Stopping OpenDJ server...
Stopping Server...
[03/Jun/2013:10:00:49 +0200] category=BACKEND severity=NOTICE
 msgID=9896306 msg=The backend userRoot is now taken offline
[03/Jun/2013:10:00:49 +0200] category=CORE severity=NOTICE
 msgID=458955 msg=The Directory Server is now stopped

*OpenDJ successfully removed

$
```

Removing the package does not remove your data or configuration. You must remove `/opt/opendj` manually to get rid of all files.

## To Uninstall the RPM Package
When you uninstall the RPM package from the command-line, OpenDJ directory server is stopped if it is running.

* Remove the package from your system:

```bash
# rpm -e opendj
Pre Uninstall - uninstall
Stopping Server...
[03/Jun/2013:10:42:46 +0200] category=BACKEND severity=NOTICE
 msgID=9896306 msg=The backend userRoot is now taken offline
[03/Jun/2013:10:42:46 +0200] category=CORE severity=NOTICE
 msgID=458955 msg=The Directory Server is now stopped
Post Uninstall - uninstall
OpenDJ successfully removed.
#
```

Removing the package does not remove your data or configuration. You must remove `/opt/opendj` manually to get rid of all files.

### 6.1.1. ACI Targets

The seven types of ACI targets identify the objects to which the ACI applies. Most expressions allow you to use either `=` to specify that the target should match the value or `!=` to specify that the target should not match the value:
****

**`(target [!]= "ldap:///DN")`**

Sets the scope to the entry with distinguished name _DN_, and to child entries.

You can use asterisks, `*`, to replace attribute types, attribute values, and entire DN components. In other words, the following specification targets both `uid=bjensen,ou=People,dc=example,dc=com` and also `cn=Frank Zappa,ou=Musicians,dc=example,dc=com`:

```bash
(target = "ldap:///*=*,*,dc=example,dc=com")
```

The _DN_ must be in the subtree of the entry on which the ACI is defined.

If you do not specify `target`, then the entry holding this ACI will be affected. If `targetscope` is also omitted, then this entry and all subordinates will be affected.
****

**`(targetattr [!]= "attr-list")`**

Replace _attr-list_ with a list of attribute type names, such as `userPassword`, separating multiple attribute type names with `||`.

This specification affects the entry where the ACI is located, or the entries specified by other targets in the ACI.

You can use an asterisk, `*`, to specify all user attributes, although you will see better performance when explicitly including or excluding attribute types needed. You can use a plus sign, `+`, to specify all operational attributes.

Note that a negated _attr-list_ of operational attributes will only match other operational attributes and never any user attributes, and vice-versa.

If you do not include this target specification, then by default no attributes are affected by the ACI.
****

**`(targetfilter [!]= "ldap-filter")`**

Sets the scope to match the _ldap-filter_ dynamically, as in an LDAP search. The _ldap-filter_ can be any valid LDAP filter.
****

**`(targattrfilters [!]= "expression")`**

Use this target specification when managing changes made to particular attributes.

Here _expression_ takes one of the following forms. Separate expressions with semicolons (`;`):

```bash
op=attr1:filter1[&& attr2:filter2 …][;op=attr3:filter3[&& attr4:filter4 …] …]
```

Here _op_ can be either `add` for operations creating attributes, or `del` for operations removing them. Replace _attr_ with an attribute type. Replace _filter_ with an LDAP filter that corresponds to the _attr_ attribute type.
****

**`(targetscope = "base|onelevel|subtree|subordinate")`**

Here `base` refers to the entry where the ACI is defined, `onelevel` to immediate children, `subtree` to the base entry and all children, and `subordinate` to all children only.

If you do not specify `targetscope`, then the default is `subtree`.
****

**`(targetcontrol [!]= "OID")`**

Replace _OID_ with the object identifier for the LDAP control to target. Separate multiple OIDs with `||`.

To use an LDAP control, the bind DN user must have `allow(read)` permissions.

This target cannot be restricted to a specific subtree by combining it with another target.
****

**`(extop [!]= "OID")`**

Replace _OID_ with the object identifier for the extended operation to target. Separate multiple OIDs with `||`.

To use an LDAP extended operation, the bind DN user must have `allow(read)` permissions.

This target cannot be restricted to a specific subtree by combining it with another target.
****

### 6.1.2. ACI Permissions

ACI permission definitions take one of the following forms:

```bash
allow(action[, action …])
```
```bash
deny(action[, action …])
```

**Tip**

> Although `deny` is supported, avoid restricting permissions by using `deny`. Instead, explicitly `allow` access only where needed. What looks harmless and simple in your lab examples can grow difficult to maintain in a real-world deployment with nested ACIs.

Replace _action_ with one of the following:
****

**`add`**

Entry creation, as for an LDAP add operation.
****

**`all`**

All permissions, except `export, import, proxy`.
****

**`compare`**

Attribute value comparison, as for an LDAP compare operation.
****

**`delete`**

Entry deletion, as for an LDAP delete operation.
****

**`export`**

Entry export during a modify DN operation.

Despite the name, this action is unrelated to LDIF export operations.
****

**`import`**

Entry import during a modify DN operation.

Despite the name, this action is unrelated to LDIF import operations.
****

**`proxy`**

Access the ACI target using the rights of another user.
****

**`read`**

Read entries and attributes, or use an LDAP control or extended operation.
****

**`search`**

Search the ACI targets. Needs to be combine with `read` in order to read the search results.
****

**`selfwrite`**

Add or delete own DN from a group.
****

**`write`**

Modify attributes on ACI target entries.
****