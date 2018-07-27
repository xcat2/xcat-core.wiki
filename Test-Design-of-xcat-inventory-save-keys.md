## Introduction

This document provides an overview of test xcat-inventory save credential keys for export and import. This test plan is intended for the use of xCAT FVT team.

The test is against xCAT version 2.14.3. The build of xCAT will be picked up from the xcat.org 

The xcat inventory credential save design is under https://github.com/xcat2/xcat-inventory/pull/75

### Affected files
The follow files will be effected.
```
    ├── etc
    │   └── xcat
    │       ├── ca
    │       │   ├── ca-cert.pem
    │       │   └── private
    │       │       └── ca-key.pem
    │       └── cert
    │           └── server-cred.pem
    └── root
        └── .xcat
            └── client-key.pem
```    
### Test steps
1. backup all credential key files.
2. Run "xcat-inventory export -t credential -d /tmp/credential" to save the files to directory /tmp/credential
3. Check if the operation succeeds. And check the files are the same.
4. Run "xcat-inventory import -t credential -d /tmp/credential" to import the files to xcat db
5. Check if all the credential files are the same with the files which are saved in step 1.
