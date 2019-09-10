# Setup server 
```bash
./setup -h localhost -p 1389 --ldapsPort 1636 --adminConnectorPort 4444 --enableStartTLS --generateSelfSignedCertificate --rootUserDN "cn=Directory Manager" --rootUserPassword password --baseDN dc=example,dc=com --addBaseEntry --cli --acceptLicense --no-prompt 
```

# Check server status 
```bash
bin/status --bindDN "cn=Directory Manager" --bindPassword password
```

# Initialize replication between two servers

