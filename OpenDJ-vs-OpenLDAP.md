# Version
* [OpenDJ 4.2.5](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/4.2.5) with default config on Java 11
* [OpenLDAP 2.4.5 slapd  (Ubuntu) (Oct 23 2018 12:47:19)](https://www.openldap.org/software/download/) with default config + MDB database

# Environment 
For stress test used single host with [jmeter](https://jmeter.apache.org/download_jmeter.cgi) plan and thread pool like 256 concurrent users in simple loop: 
* Bind 
* Add
* Search
* Compare
* Modify
* Delete
* Unbind

For run test use script:
```bash
jmeter -n -t stress.jmx -l /tmp/result.txt -e -o /tmp/report
```

# Before import 100K entry

# After import 100K entry