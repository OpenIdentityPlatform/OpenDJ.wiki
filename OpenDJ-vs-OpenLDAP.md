# Version

Community versions without any tuning:
* [OpenDJ 4.2.5](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/4.2.5) with default config on Java 11
* [OpenLDAP 2.4.5 slapd  (Ubuntu) (Oct 23 2018 12:47:19)](https://www.openldap.org/software/download/) with default config on MDB store

# Environment 

For stress test used single node with [jmeter](https://jmeter.apache.org/download_jmeter.cgi) thread pool like 256 concurrent users in simple loop: 
* Bind 
* Add
* Search
* Compare
* Modify
* Delete
* Unbind

[Download test plan and results](stress/OpenDJ_vs_OpenLDAP.zip)

# Before import 100K entry

## OpenLDAP

```bash
/tmp/apache-jmeter-5.0/bin/jmeter -n -t openldap.jmx -l openldap.result -e -o /tmp/OpenDJ_vs_OpenLDAP/openldap
Creating summariser <summary>
Created the tree successfully using openldap.jmx
Starting the test @ Mon Nov 26 23:23:21 MSK 2018 (1543263801314)
Waiting for possible Shutdown/StopTestNow/Heapdump message on port 4445
Warning: Nashorn engine is planned to be removed from a future JDK release
summary +   4303 in 00:00:08 =  522.0/s Avg:   404 Min:     0 Max:  4118 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary +  26862 in 00:00:30 =  895.6/s Avg:   290 Min:     0 Max:  6631 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary =  31165 in 00:00:38 =  815.0/s Avg:   306 Min:     0 Max:  6631 Err:     0 (0.00%)
summary +  29115 in 00:00:30 =  970.5/s Avg:   261 Min:     0 Max:  5004 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary =  60280 in 00:01:08 =  883.4/s Avg:   284 Min:     0 Max:  6631 Err:     0 (0.00%)
summary +  11656 in 00:00:30 =  388.5/s Avg:   635 Min:     0 Max:  6178 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary =  71936 in 00:01:38 =  732.3/s Avg:   341 Min:     0 Max:  6631 Err:     0 (0.00%)
summary +  21236 in 00:00:30 =  707.2/s Avg:   328 Min:     0 Max:  6444 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary =  93172 in 00:02:08 =  726.4/s Avg:   338 Min:     0 Max:  6631 Err:     0 (0.00%)
summary +  13378 in 00:00:30 =  446.3/s Avg:   652 Min:     0 Max:  9305 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 106550 in 00:02:38 =  673.4/s Avg:   377 Min:     0 Max:  9305 Err:     0 (0.00%)
summary +  31598 in 00:00:30 = 1053.2/s Avg:   232 Min:     0 Max:  3318 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 138148 in 00:03:08 =  733.9/s Avg:   344 Min:     0 Max:  9305 Err:     0 (0.00%)
summary +  26015 in 00:00:30 =  867.2/s Avg:   307 Min:     0 Max:  4804 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 164163 in 00:03:38 =  752.2/s Avg:   338 Min:     0 Max:  9305 Err:     0 (0.00%)
summary +  28459 in 00:00:30 =  948.5/s Avg:   256 Min:     0 Max:  5671 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 192622 in 00:04:08 =  776.0/s Avg:   326 Min:     0 Max:  9305 Err:     0 (0.00%)
summary +  17757 in 00:00:30 =  591.8/s Avg:   444 Min:     0 Max:  6104 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 210379 in 00:04:38 =  756.1/s Avg:   336 Min:     0 Max:  9305 Err:     0 (0.00%)
summary +  24281 in 00:00:22 = 1081.7/s Avg:   244 Min:     0 Max:  4354 Err:     0 (0.00%) Active: 0 Started: 256 Finished: 256
summary = 234660 in 00:05:01 =  780.4/s Avg:   327 Min:     0 Max:  9305 Err:     0 (0.00%)
Tidying up ...    @ Mon Nov 26 23:28:22 MSK 2018 (1543264102456)
... end of run
```

## OpenDJ

```bash
/tmp/apache-jmeter-5.0/bin/jmeter -n -t opendj.jmx -l opendj.result -e -o /tmp/OpenDJ_vs_OpenLDAP/opendj
Creating summariser <summary>
Created the tree successfully using opendj.jmx
Starting the test @ Mon Nov 26 23:46:49 MSK 2018 (1543265209703)
Waiting for possible Shutdown/StopTestNow/Heapdump message on port 4445
Warning: Nashorn engine is planned to be removed from a future JDK release
summary +   6118 in 00:00:09 =  674.5/s Avg:   362 Min:     0 Max:  2399 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary +  33403 in 00:00:30 = 1113.5/s Avg:   228 Min:     0 Max:  1296 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary =  39521 in 00:00:39 = 1011.6/s Avg:   249 Min:     0 Max:  2399 Err:     0 (0.00%)
summary +  32584 in 00:00:30 = 1086.2/s Avg:   235 Min:     0 Max:  2058 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary =  72105 in 00:01:09 = 1044.0/s Avg:   243 Min:     0 Max:  2399 Err:     0 (0.00%)
summary +  37178 in 00:00:30 = 1239.3/s Avg:   207 Min:     0 Max:  1554 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 109283 in 00:01:39 = 1103.1/s Avg:   231 Min:     0 Max:  2399 Err:     0 (0.00%)
summary +  34568 in 00:00:30 = 1152.3/s Avg:   221 Min:     0 Max:  1419 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 143851 in 00:02:09 = 1114.5/s Avg:   228 Min:     0 Max:  2399 Err:     0 (0.00%)
summary +  35920 in 00:00:30 = 1197.3/s Avg:   213 Min:     0 Max:  1680 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 179771 in 00:02:39 = 1130.2/s Avg:   225 Min:     0 Max:  2399 Err:     0 (0.00%)
summary +  35965 in 00:00:30 = 1198.8/s Avg:   213 Min:     0 Max:  1272 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 215736 in 00:03:09 = 1141.0/s Avg:   223 Min:     0 Max:  2399 Err:     0 (0.00%)
summary +  34424 in 00:00:30 = 1147.5/s Avg:   223 Min:     0 Max:  1468 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 250160 in 00:03:39 = 1141.9/s Avg:   223 Min:     0 Max:  2399 Err:     0 (0.00%)
summary +  35610 in 00:00:30 = 1187.0/s Avg:   215 Min:     0 Max:  2426 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 285770 in 00:04:09 = 1147.4/s Avg:   222 Min:     0 Max:  2426 Err:     0 (0.00%)
summary +  35536 in 00:00:30 = 1184.5/s Avg:   214 Min:     0 Max:  1470 Err:     0 (0.00%) Active: 256 Started: 256 Finished: 0
summary = 321306 in 00:04:39 = 1151.3/s Avg:   221 Min:     0 Max:  2426 Err:     0 (0.00%)
summary +  24683 in 00:00:21 = 1161.3/s Avg:   221 Min:     0 Max:  1826 Err:     0 (0.00%) Active: 0 Started: 256 Finished: 256
summary = 345989 in 00:05:00 = 1152.1/s Avg:   221 Min:     0 Max:  2426 Err:     0 (0.00%)
Tidying up ...    @ Mon Nov 26 23:51:51 MSK 2018 (1543265511256)
... end of run
```
# After import 100K entry