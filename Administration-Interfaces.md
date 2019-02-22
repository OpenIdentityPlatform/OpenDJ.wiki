# Chapter 2. Administration Interfaces and Tools
This chapter covers OpenDJ administration tools. In this chapter you will learn to:

* Find and run OpenDJ control panel

* Find and run OpenDJ command-line tools

OpenDJ server software installs with a cross-platform, Java Swing-based control panel for many day-to-day tasks. OpenDJ server software also installs command-line tools for configuration and management tasks.

This chapter is one of the few to include screen shots of the control panel. Most examples make use of the command-line tools. Once you understand the concepts and how to use the command-line tools, you only need to know where to start in the control panel to accomplish what you set out to do.

At a protocol level, administration tools and interfaces connect to servers through a different network port than that used to listen for traffic from other client applications.

This chapter takes a quick look at the tools for managing directory services.

## 2.1. Control Panel
OpenDJ control panel offers a GUI for managing both local and remote servers. You choose the server to manage when you start the control panel. The control panel connects to the administration server port, making a secure LDAPS connection.

The version of OpenDJ control panel must be the same as the target version of OpenDJ directory server.

Start OpenDJ control panel by running the `**control-panel command**`, described in [control-panel](Reference#control-panel-start-the-OpenDJ-graphical-admin-interface):

* (Linux, Solaris) Run `**/path/to/opendj/bin/control-panel**`.

* (Windows) Double-click `C:\path\to\opendj\bat\control-panel.bat`.

* (Mac OS X) Double-click `/path/to/opendj/bin/ControlPanel.app`.

When you log in to OpenDJ control panel, you authenticate over LDAP. This means that if users can run the control panel, they can use it to manage a running server. Yet, to start and stop the server process through OpenDJ control panel, you must start the control panel on the system where OpenDJ runs, as the user who owns the OpenDJ server files (such as the user who installed OpenDJ). In other words, the OpenDJ control panel does not do remote process management.

![OpenAM Configuration Start](images/quickstart/openam-conf-start.png)
OpenDJ control panel displays key information about the server.

Down the left side of OpenDJ control panel, notice what you can configure:
***

**Directory Data**

Directory data provisioning is typically not something you do by hand in most deployments. Usually entries are created, modified, and deleted through specific directory client applications. The Manage Entries window can be useful in the lab as you design and test directory data and if you modify individual ACIs or debug issues with particular entries.

![OpenAM Configuration Start](images/quickstart/openam-conf-start.png)
The Manage Entries window can check that your changes are valid before sending the request to the directory.

Additionally, the Directory Data list makes it easy to create a new base DN, and then import user data for the new base DN from LDAP Data Interchange Format (LDIF) files. You can also use the tools in the list to export user data to LDIF, and to backup and restore user data.
***

**Schema**

The Manage Schema window lets you browse and modify the rules that define how data is stored in the directory. You can add new schema definitions such as new attribute types and new object classes while the server is running, and the changes you make take effect immediately.
***

**Indexes**

The Manage Indexes window gives you a quick overview of all the indexes currently maintained for directory attributes. To protect your directory resources from being absorbed by costly searches on unindexed attributes, you may choose to keep the default behavior, preventing unindexed searches, instead adding indexes required by specific applications. (Notice that if the number of user data entries is smaller than the default resource limits, you can still perform what appear to be unindexed searches. That is because the `dn2id` index returns all user data entries without hitting a resource limit that would make the search unindexed.)

OpenDJ control panel also allows you to verify and rebuild existing indexes, which you may have to do after an upgrade operation, or if you have reason to suspect index corruption.
***

**Monitoring**

The Monitoring list gives you windows to observe information about the system, the Java Virtual Machine (JVM) used, and indications about how the cache is used, whether the work queue has been filling up, as well as details about the database. You can also view the numbers and types of requests arriving over the connection handlers, and the current tasks in progress as well.
***

**Runtime Options**

If you did not set appropriate JVM runtime options during the installation process, this is the list that allows you to do so through the control panel.
***

## 2.2. Command-Line Tools
Before you try the examples in this guide, set your PATH to include the OpenDJ directory server tools. The location of the tools depends on the operating environment and on the packages used to install OpenDJ. Table 2.1, Paths To Administration Tools indicates where to find the tools.

**_Table 2.1. Paths To Administration Tools_**

| OpenDJ running on...        |	OpenDJ installed from... |	Default path to tools... |
|:----------------------------|:-------------------------|:------------------------------|
| Apple Mac OS X, Linux distributions, Oracle Solaris |	.zip |	`/path/to/opendj/bin` |
| Linux distributions |	.deb, .rpm |	`/opt/opendj/bin` |
| Microsoft Windows |	.zip |	`C:\path\to\opendj\bat` |
| Oracle Solaris |	SVR4 |	`/usr/opendj/bin` |


You find the installation and upgrade tools, `**setup**`, `**upgrade**`, and `**uninstall**`, in the parent directory of the other tools, as these tools are not used for everyday administration. For example, if the path to most tools is `/path/to/opendj/bin` you can find these tools in `/path/to/opendj`. For instructions on how to use the installation and upgrade tools, see the [Installation Guide](Installation-Guide#Installing-OpenDJ-Servers).

All OpenDJ command-line tools take the `--help` option.

All commands call Java programs and therefore involve starting a JVM.

Table 2.2, "Tools and Server Constraints" indicates the constraints, if any, that apply when using a command-line tool with a directory server.

**_Table 2.2. Tools and Server Constraints_**

| Commands            |	Constraints    |
|:--------------------|:---------------|
|**`backendstat`** <br /> **`create-rc-script`** <br /> **`dsjavaproperties`** <br /> **`encode-password`** <br /> **`list-backends`** <br /> **`setup`** <br /> **`start-ds`** <br /> **`upgrade`** <br /> **`windows-service`** | These commands must be used with the local OpenDJ directory server in the same installation as the tools. <br /> These commands are not useful with non-OpenDJ directory servers.|
| **`control-panel`** <br /> **`dsconfig`** <br /> **`export-ldif`** <br /> **`import-ldif`** <br /> **`manage-account`** <br /> **`manage-tasks`** <br /> **`rebuild-index`** <br /> **`restore`** <br /> **`status`** <br /> **`stop-ds`** <br /> **`uninstall`** <br /> **`verify-index`** | These commands must be used with OpenDJ directory server having the same version as the command. <br /> These commands are not useful with non-OpenDJ directory servers. |
|**`dsreplication`**| With one exception, this command can be used with current and previous OpenDJ directory server versions. The one exception is the **`dsreplication reset-change-number`** subcommand, which requires OpenDJ directory server version 3.0.0 or later. <br /> This commands is not useful with other types of directory servers.|
|**`make-ldif`**| This command depends on template files. The template files can make use of configuration files installed with OpenDJ directory server under `config/MakeLDIF/`. <br /> The LDIF output can be used with OpenDJ and other directory servers.|
|**`base64`** <br /> **`ldapcompare`** <br /> **`ldapdelete`** <br /> **`ldapmodify`** <br /> **`ldappasswordmodify`** <br /> **`ldapsearch`** <br /> **`ldif-diff`** <br /> **`ldifmodify`** <br /> **`ldifsearch`**| These commands can be used independently of OpenDJ directory server, and so are not tied to a specific version.|

The following list uses the UNIX names for the commands. On Windows all command-line tools have the extension .bat:
****

**`backendstat`**

Debug databases for pluggable backends.

For details see [backendstat](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/backendstat-1.html).
****

**`backup`**

Back up or schedule backup of directory data.

For details see [backup](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/backup-1.html).
****

**`base64`**

Encode and decode data in base64 format.

Base64-encoding represents binary data in ASCII, and can be used to encode character strings in LDIF, for example.

For details see [base64](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/base64-1.html).
****

**`create-rc-script`** **(UNIX)**

Generate a script you can use to start, stop, and restart the server either directly or at system boot and shutdown. Use `create-rc-script -f` _`script-file`_.

For details see [create-rc-script](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/create-rc-script-1.html).
****

**`dsconfig`**

The **`dsconfig`** command is the primary command-line tool for viewing and editing an OpenDJ configuration. When started without arguments, **`dsconfig`** prompts you for administration connection information. Once connected it presents you with a menu-driven interface to the server configuration.

When you pass connection information, subcommands, and additional options to **`dsconfig`**, the command runs in script mode and so is not interactive.

You can prepare **`dsconfig`** batch scripts by running the command with the `--commandFilePath` option in interactive mode, then reading from the batch file with the `--batchFilePath` option in script mode. Batch files can be useful when you have many **`dsconfig`** commands to run and want to avoid starting the JVM for each command.

Alternatively, you can read commands from standard input by using the `--batch` option.

For details see [dsconfig](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/dsconfig-1.html).
****

**`dsjavaproperties`**

Apply changes you make to `opendj/config/java.properties`, which sets Java runtime options.

For details see [dsjavaproperties](Reference#dsjavaproperties-apply-OpenDJ-Java-home-and-JVM-settings).
****

**`dsreplication`**

Configure data replication between directory servers to keep their contents in sync.

For details see [dsreplication](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/dsreplication-1.html).
****

**`encode-password`**

Encode a cleartext password according to one of the available storage schemes.

For details see [encode-password](Reference#encode-password-encode-a-password-with-an-OpenDJ-storage-scheme).
****

**`export-ldif`**

Export directory data to LDIF, the standard, portable, text-based representation of directory content.

For details see [export-ldif](Reference#export-ldif-export-OpenDJ-directory-data-in-LDIF).
****

**`import-ldif`**

Load LDIF content into the directory, overwriting existing data. It cannot be used to append data to the backend database.

For details see [import-ldif](Reference#import-ldif-import-OpenDJ-directory-data-from-LDIF).
****

**`ldapcompare`**

Compare the attribute values you specify with those stored on entries in the directory.

For details see [ldapcompare](Reference#ldapcompare-perform-LDAP-compare-operations).
****

**`ldapdelete`**

Delete one entry or an entire branch of subordinate entries in the directory.

For details see [ldapdelete](Reference#ldapdelete-perform-LDAP-delete-operations).
****

**`ldapmodify`**

Modify the specified attribute values for the specified entries.

Use the **`ldapmodify`** command with the `-a` option to add new entries.

For details see [ldapmodify](Reference#ldapmodify-perform-LDAP-modify-add-delete-mod-DN-operations).
****

**`ldappasswordmodify`**

Modify user passwords.

For details see [ldappasswordmodify](Reference#ldappasswordmodify-perform-LDAP-password-modifications).
****

**`ldapsearch`**

Search a branch of directory data for entries that match the LDAP filter you specify.

For details see [ldapsearch](Reference#ldapsearch-perform-LDAP-search-operations).
****

**`ldif-diff`**

Display differences between two LDIF files, with the resulting output having LDIF format.

For details see [ldif-diff](Reference#ldif-diff-compare-small-LDIF files).
****

**`ldifmodify`**

Similar to the **`ldapmodify`** command, modify specified attribute values for specified entries in an LDIF file.

For details see [ldifmodify](Reference#ldifmodify-apply-LDIF-changes-to-LDIF).
****

**`ldifsearch`**

Similar to the **`ldapsearch`** command, search a branch of data in LDIF for entries matching the LDAP filter you specify.

For details see [ldifsearch](Reference#ldifsearch-search-LDIF-with-LDAP-filters) in the Reference.
****

**`list-backends`**

List backends and base DNs served by OpenDJ directory server.

For details see [list-backends](Reference#list-backends-list-OpenDJ-backends-and-base-DNs).
****

**`make-ldif`**

Generate directory data in LDIF based on templates that define how the data should appear.

The **`make-ldif`** command is designed to help generate test data that mimics data expected in production, but without compromising real, potentially private information.

For details see [make-ldif](Reference#make-ldif-generate-test-LDIF).
****

**`manage-account`**

Lock and unlock user accounts, and view and manipulate password policy state information.

For details see [manage-account](Reference#manage-account-manage-state-of-OpenDJ-server-accounts).
****

**`manage-tasks`**

View information about tasks scheduled to run in the server, and cancel specified tasks.

For details see [manage-tasks](Reference#manage-tasks-manage-OpenDJ-server-administration-tasks).
****

**`rebuild-index`**

Rebuild an index stored in an indexed backend.

For details see [rebuild-index](Reference#rebuild-index-rebuild-index-after-configuration-change).
****

**`restore`**

Restore data from backup.

For details see [restore](Reference#restore-restore-OpenDJ-directory-data-backups).
****

**`start-ds`**

Start OpenDJ directory server.

For details see [start-ds](https://cdn.rawgit.com/wiki/OpenIdentityPlatform/OpenDJ/docbkx/webhelp/man-pages/start-ds-1.html).
****

**`status`**

Display information about the server.

For details see [status](Reference#status-display-basic-OpenDJ-server-information).
****

**`stop-ds`**

Stop OpenDJ directory server.

For details see [stop-ds](Reference#stop-ds-stop-OpenDJ-directory-server).
****

**`verify-index`**

Verify that an index stored in an indexed backend is not corrupt.

For details see [verify-index](Reference#stop-ds-stop-OpenDJ-directory-server).
****

**`windows-service`** **(Windows)**

Register OpenDJ as a Windows Service.

For details see [windows-service](Reference#windows-service-register-OpenDJ-as-a-Windows-Service).
****