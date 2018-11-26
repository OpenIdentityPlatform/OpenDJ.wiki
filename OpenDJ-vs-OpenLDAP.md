# Version
* [OpenDJ 4.2.5](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/4.2.5) with default config on Java 11
* [OpenLDAP 2.4.5 slapd  (Ubuntu) (Oct 23 2018 12:47:19)](https://www.openldap.org/software/download/) with default config on MDB database

# Environment 
For stress test used single node with thread pool like 256 concurrent users in simple loop: 
* Bind 
* Add
* Search
* Compare
* Modify
* Delete
* Unbind

[Download test plan and results](stress/OpenDJ_vs_OpenLDAP.zip)

For run test use [jmeter](https://jmeter.apache.org/download_jmeter.cgi) with script:
```bash
apache-jmeter-5.0/bin/jmeter -n -t openldap.jmx -l openldap.result -e -o /tmp/OpenDJ_vs_OpenLDAP/openldap
```

# Before import 100K entry

# After import 100K entry