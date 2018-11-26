# Version
* [OpenDJ 4.2.5](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/4.2.5) with default config on Java 11
* [OpenLDAP 2.4.5 slapd  (Ubuntu) (Oct 23 2018 12:47:19)](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/4.2.5) with default config + MDB database

# Test plan
256 concurrent users with loop: 
* Bind 
* Add
* Search
* Compare
* Modify
* Delete
* Unbind

# Before import 100K entry

# After import 100K entry
