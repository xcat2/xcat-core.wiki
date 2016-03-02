
# xCAT 2.9.3 is ONLY released for AIX 

## New Functions and Changes in Behavior

* New Operating System Support

  * AIX 7.2.0, AIX 7.1.4.1

    Diskfull Install

    Verified updatenode command

    Verified syncfile mechanism

* New Features

  * Support the new format 'file -> **(noderange for permitted nodes)** file' in synclist file for file syncing. With this feature you can specify which nodes this entry applies for.

  * Support **updatenode -S -u** for aix to only do update but not install new packages.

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

## Key bug fixes

* Fix the issue that **xcatd** displays error message when performing restart. Fix the issue that restart xcatd causes core dump on AIX. [Issue 573](https://github.com/xcat2/xcat-core/issues/573)

* Fix the issue that the customized value in **site.xcatsslversion** will be overwritten when update xCAT. [Issue 569](https://github.com/xcat2/xcat-core/issues/569)

* Fix the issue that the command **rspconfig <node> sshcfg** cannot display the correct state for **sshcfg**. [Issue 352](https://github.com/xcat2/xcat-core/issues/352)

## Restrictions and Known Problems

* If you want to update both the xCAT and AIX from **AIX7.1 + xCAT 2.9.2** to **AIX7.2 + xCAT 2.9.3**, following procedure is a good reference:

  1. Update AIX from 7.1 to 7.2 first;
  2. Remove the incorrect rpm packages which were installed for AIX 7.1

    ~~~~
     rpm -e perl-Expect-1.21-3 perl-Digest-SHA-5.48-3 perl-IO-Stty-0.03-2 net-snmp-5.7.2-3 net-snmp-devel-5.7.2-3 net-snmp-perl-5.7.2-3  perl-version-0.82-2 perl-Crypt-SSLeay
    ~~~~

  3. Install xcat dependency packages:

    ~~~~~
    ./instoss
    ~~~~~
  4. If you get the message "ln: 0653-421 /lib/libperl.a exists. Specify -f to remove /lib/libperl.a before linking." when updating xcat-dep , remove symbol link "/lib/libperl.a".

    ~~~~
    rm /lib/libperl.a
    ~~~~

  5. Install xCAT

    ~~~~
    ./instxcat
    ~~~~

Refer to: [Issue 691](https://github.com/xcat2/xcat-core/issues/691). The detail steps are listed on issue 691.

