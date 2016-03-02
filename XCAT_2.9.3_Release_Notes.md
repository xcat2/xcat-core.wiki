
# xCAT 2.9.3 is ONLY released for AIX 

## New Functions and Changes in Behavior

* New Hardware Support

  * Support IBM Power 8 server

    For the hardware control, only HMC-based hardware management is supported.

    The following hardware control commands have been verified: ``rpower,rcons,rinv,rvitals,rspconfig,rflash``

* New Operating System Support

  * AIX 6.1.9.30 and AIX 7.1.3.45 and AIX 7.2.0

    Diskfull Install

    Verified updatenode command

    Verified syncfile mechanism



## Test Environment
###xCAT core packages tar ball: 
* [core-aix-2.9.2.tar.gz](http://sourceforge.net/projects/xcat/files/xcat/2.9.x_AIX/core-aix-2.9.2.tar.gz)

###xCAT dependency package verified with this xCAT release: 

The following xCAT dependency packages were built against AIX 7.2

* perl-DBD-SQLite ver 1.48
* perl-DBI ver 1.634
* perl-Debug-Trace ver 0.05
* perl-Digest-HMAC ver 1.03
* perl-Digest-MD5 ver 2.54
* perl-Digest-SHA ver 5.95
* perl-Digest-SHA1 ver 2.13
* perl-Socket-SSL ver 1.38
* perl-IO-Tty ver 1.12
* perl-Net-DNS ver 1.04
* perl-Net-IP ver 1.26
* perl-Net-Telnet ver 3.04
* perl-XML-Simple ver 2.22
* net-snmp ver 5.7.3
* cURL ver 7.46.0

Only SQLite is supported on AIX 7.2. MySQL and PostgreSQL is not supported on AIX 7.2.

### Operating Systems which have been verified:


### Hardware Platform which have been verified:  


## Restrictions and Known Problems
* If you want to update 2.9.2 on aix71 to 2.9.3 on aix72 please reference: https://github.com/xcat2/xcat-core/issues/691. The detail steps are listed on issue 691.