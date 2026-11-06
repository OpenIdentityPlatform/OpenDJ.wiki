<!--
The contents of this file are subject to the terms of the Common Development and
Distribution License (the License). You may not use this file except in compliance with the
License.

You can obtain a copy of the License at legal/CDDLv1.0.txt. See the License for the
specific language governing permission and limitations under the License.

When distributing Covered Software, include this CDDL Header Notice in each file and include
the License file at legal/CDDLv1.0.txt. If applicable, add the following below the CDDL
Header, with the fields enclosed by brackets [] replaced by your own identifying
information: "Portions copyright [year] [name of copyright owner]".

Portions Copyright 2026 3A Systems, LLC.
-->

# How-To Guides

The maintained guides are now part of the [OpenDJ documentation](https://doc.openidentityplatform.org/opendj/how-to/).

* [Find a procedure](https://doc.openidentityplatform.org/opendj/how-to/tasks) — installation, status, backup, replication, indexes, TLS and Docker persistence.
* [How To Run OpenDJ in Kubernetes](https://doc.openidentityplatform.org/opendj/how-to/kubernetes)
* [How to Setup OpenDJ with BCFKS FIPS Key Store Type support](https://doc.openidentityplatform.org/opendj/how-to/bcfks)
* [Using a Relational Database as an LDAP Backend](https://doc.openidentityplatform.org/opendj/how-to/jdbc-backend)
* [How to Run OpenDJ based Embedded LDAP in Spring Boot Application](https://doc.openidentityplatform.org/opendj/how-to/embedded-ldap)
* [REST Access to OpenDJ Directory Server](https://doc.openidentityplatform.org/opendj/how-to/rest-access)
* [How to delegate password reset permissions](https://doc.openidentityplatform.org/opendj/how-to/delegate-password-reset)
* [How to generate test LDIF data and import to LDAP server OpenDJ](https://doc.openidentityplatform.org/opendj/how-to/generate-test-data)
* [TIP: How to Persist OpenDJ Docker Container Data Between Restarts](https://doc.openidentityplatform.org/opendj/install-guide/chap-install#install-docker)
* [Cassandra backend](https://doc.openidentityplatform.org/opendj/how-to/cassandra-backend)
* [Debug a local instance](https://doc.openidentityplatform.org/opendj/how-to/debug-instance)

Please submit documentation changes to the [OpenDJ repository](https://github.com/OpenIdentityPlatform/OpenDJ/tree/master/opendj-doc-generated-ref/src/main/asciidoc).

## Former recipe locations

The headings below retain links into the former collection.

## Get last version

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/install-guide/chap-install#command-line-install).

## Setup server

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/install-guide/chap-install#command-line-install).

## Clean and reinstall server

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/install-guide/chap-uninstall).

## Check server status

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-monitoring#monitoring-status-and-tasks).

## Backup and restore

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-backup-restore).

## Initialize replication between two servers

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-replication).

## Disable replication on server

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-replication#stop-repl-permanent).

## List all indexes

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-indexing).

## Rebuild Degraded Indexes ONLINE

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-indexing#rebuild-degraded-indexes-example).

## List the available protocols and cipher suites, read the supportedTLSProtocols and supportedTLSCiphers

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-connection-handlers#tls-protocols-cipher-suites).

## Allow only TLSv1.2 ssl-protocol

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-connection-handlers#tls-protocols-cipher-suites).

## Use Self Signed Certificate

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/admin-guide/chap-connection-handlers#setup-server-cert). For the Docker image, pass a PKCS#12 file with `OPENDJ_SSL_OPTIONS`; see [the Docker image README](https://github.com/OpenIdentityPlatform/OpenDJ/blob/master/opendj-packages/opendj-docker/README.md).

## Store LDAP catalog data in CASSANDRA noSQL cluster

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/how-to/cassandra-backend).

## Store LDAP catalog data in JDBC databse

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/how-to/jdbc-backend).

## Debug instance

See [the maintained procedure](https://doc.openidentityplatform.org/opendj/how-to/debug-instance).
