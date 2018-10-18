# Installing OpenDJ Servers

## To Prepare For Installation

## To Install OpenDJ Directory Server With the GUI

## To Start OpenDJ Control Panel

## To Separate OpenDJ Directory Server Tools From Data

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
